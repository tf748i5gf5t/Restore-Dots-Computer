# Restore the ChatGPT Dot's  Computer from the Dot's browser

## Quick fix

Download any file so you can open the file manager.

![914801257143e0d8c9cd6318069e3f8c](914801257143e0d8c9cd6318069e3f8c.png)

![2](2.png)

Right-click and open a terminal.

![efd78773f80e3b07ebdbcf9439730778](efd78773f80e3b07ebdbcf9439730778.png)

![3](3.png)

Choose **Terminal > Find...** to give the terminal input focus.

![4](4.png)

Enter and run the following commands:

```bash
export DISPLAY=:0 XAUTHORITY=$(ls /dev/shm/codex-orbit-desktop/runtime-*/Xauthority|head -1) DBUS_SESSION_BUS_ADDRESS=unix:path=$(ls -d /dev/shm/codex-orbit-desktop/runtime-*/bus|head -1)
(setsid xfsettingsd &); (setsid xfwm4 --replace &); sleep 1; (setsid xfce4-panel &); (setsid xfdesktop &)
```

![5](5.png)

The desktop is now restored.

![image-20261210232512761](6.png)

## 1. Environment

```text
Physical host
  └─ Kata VM                ← Kernel 6.18.64. The container runs inside the VM.
       └─ container         ← Current user: uid=1000 (agent)
            ├─ Xorg :0       ← Rootless (euid 1000), with no window manager
            ├─ neko / neko_proxy   ← Streams frames from :0 to the user over WebRTC (1364x1024@60)
            ├─ cloud-agent-desktop ← Session orchestrator (PID 125). Starts Xorg, neko, dbus, and the terminal.
            ├─ cloud-agent-browser-runtime → cdp-browser-backend → chromium
            └─ Thunar / xfce4-terminal / Mousepad / dbus / at-spi / pulseaudio
```

The following environment variables shape the desktop session.

| Variable                      | Value                                                      | Effect                                                       |
| ----------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| `DISPLAY`                     | `:0`                                                       | The only display                                             |
| `XAUTHORITY`                  | `/dev/shm/codex-orbit-desktop/runtime-<random>/Xauthority` | The directory name changes with each session, so use a wildcard to locate the file |
| `NEKO_SCREEN`                 | `1364x1024@60`                                             | Streaming resolution and full-screen dimensions              |
| `NEKO_FOCUS_SOCKET_PATH`      | `/dev/shm/codex-orbit-desktop/foreground/socket`           | Socket used to determine the foreground window               |
| `NEKO_FOCUS_NATIVE_LIFECYCLE` | `shared`                                                   | Ties the desktop lifecycle to the foreground application     |
| `BROWSER_START_CLOSED`        | `true`                                                     | The browser starts on demand and is closed by default        |

---

## 2. Symptoms

1. When the session opens, Chromium covers the entire visible area. Thunar and the terminal can open, but their windows **have no title bars and cannot be dragged, resized, or switched between through the usual controls**. With no window manager, even `Alt+Tab` is unavailable.
2. The desktop **has no taskbar or application menu**, and right-clicking the desktop brings up no context menu.
3. Closing Chromium also closes the entire desktop, including any terminal in use.

---

## 3. Root Cause Analysis

### 3.1 The session has no window manager

The process list shows Xorg and its clients, with **no `xfwm4`**. An X11 desktop consists of **an X server, a window manager, panel and desktop components, and client applications**. With only the X server in place:

- Windows have no borders or title bars because the window manager draws these decorations.
- The session has no centralized stacking or focus policy. The last window to be mapped appears on top.
- EWMH properties such as `_NET_WM_*` are absent, along with the taskbar, window switcher, and workspaces.
- Applications must choose their own positions. Without a window manager, many toolkits initially place windows off-screen (`+-100+-100`) while waiting for the window manager to take over.

### 3.2 Why the browser fills the screen

The browser backend starts Chromium on demand using launch arguments hard-coded in `cdp-browser-backend`:

```text
/opt/codex/browsers/kernel/launch
  --start-maximized
  --window-size=1364,1024          ← Matches NEKO_SCREEN exactly
  --window-position=0,0            ← Top-left origin
  --user-data-dir=/home/agent/.config/chromium
  ...
```

Without a window manager to handle the maximization request, Chromium's placement comes from `--window-size` and `--window-position`. A 1364 × 1024 window at (0, 0) covers the entire display. The browser appears to cover the desktop because its dimensions match the screen and nothing can appear above it.

### 3.3 Why the taskbar and desktop menu are missing

Neither `xfce4-panel` (the taskbar and application menu) nor `xfdesktop` (the wallpaper, desktop icons, and context menu) is running. Normally, `xfce4-session` starts these components using `~/.config/autostart`. This session uses **`cloud-agent-desktop`** as its orchestrator. It starts Xorg, neko, dbus, at-spi, and the terminal without initializing a desktop environment.

### 3.4 Why closing the browser closes the entire desktop

The session lifecycle controls this behavior:

- With `BROWSER_START_CLOSED=true`, the browser runs on demand.
- With `foreground/socket` and `NEKO_FOCUS_NATIVE_LIFECYCLE=shared`, the foreground application determines the session's foreground state.
- The browser is the sole application registered as foreground. When it exits, no foreground application remains, so the orchestrator treats the session as finished and tears it down, stopping Xorg and neko as well.

Keeping the desktop alive after closing the browser would require changing the orchestrator. The steps here let the session display other windows alongside the browser.

---

## 4. Solution

Start the desktop components from the terminal.

```bash
export DISPLAY=:0 XAUTHORITY=$(ls /dev/shm/codex-orbit-desktop/runtime-*/Xauthority|head -1) DBUS_SESSION_BUS_ADDRESS=unix:path=$(ls -d /dev/shm/codex-orbit-desktop/runtime-*/bus|head -1)
(setsid xfsettingsd &); (setsid xfwm4 --replace &); sleep 1; (setsid xfce4-panel &); (setsid xfdesktop &)
```

### What happens when you close the browser

| Option                                                       | Feasibility                                 | Details                                                      |
| ------------------------------------------------------------ | ------------------------------------------- | ------------------------------------------------------------ |
| Minimize the browser or move it to another workspace         | ✅ Available immediately                     | The session continues, and the browser behaves like a regular window. |
| Bring another application to the foreground before closing the browser | ⚠️ Depends on the orchestrator               | The `foreground/socket` must recognize the new foreground application. |
| Activate another application through the control plane       | ⚠️ Requires reverse-engineering the protocol | Involves `activate.sock` and the `bearer_token` returned by `status.sock`. Sending `{}` currently returns only the single byte `\x01`. |
| Change the orchestrator's behavior                           | ❌ Infeasible                                | `cloud-agent-desktop` runs as the agent user, but its logic is hard-coded. Changing it would alter the sandbox design. |

---

## 5. What the Window Manager Does in X11

1. **Reparenting.** The window manager places each top-level window inside a frame it creates. The frame provides the title bar and borders, so the missing title bars in this session are a symptom of the missing window manager.
2. **Stacking and focus management.** The window manager decides which windows appear on top and which receive keyboard input. Without it, the X server falls back on the most recently mapped or clicked window, with no centralized policy.
3. **EWMH.** The window manager maintains properties such as `_NET_CLIENT_LIST`, `_NET_ACTIVE_WINDOW`, and `_NET_WM_STATE`. The taskbar, `Alt+Tab` switcher, and workspaces depend on them. The window manager also handles maximization. Without one, `--start-maximized` has no effect, so the explicit window dimensions determine the size.
4. **Keyboard shortcuts.** The window manager registers `Alt+F7/F8/F9/F10`, so these shortcuts become available as soon as the window manager starts.
5. **Workspaces.** By default, `xfwm4` provides four workspaces. Moving the browser to another workspace keeps it out of view while the session continues.

An X11 desktop combines the X server, the window manager, the panel and desktop components, and the client applications. Starting the missing window manager and desktop components restores the usual desktop controls.

---

## 6. Outstanding Issues

1. **The session lifecycle** remains tied to the browser. To keep the desktop running after closing the browser, the `activate.sock` protocol used by `cloud-agent-desktop` would need to be reverse-engineered.
2. On first launch, `xfce4-panel` may display an empty panel if it has no configuration. To add a taskbar plugin, right-click the panel and choose **Panel > Add New Items**.
3. What about OpenAI? Although their actions disappointed me, I continued using GPT because Anthropic had banned my Claude account.# Restore the ChatGPT Dot's  Computer from the Dot's browser
