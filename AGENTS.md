# AGENTS.md

Instructions for AI agents that install, update, or remove NittyGriddy for a user, and for agents changing this repo. README.md has the full user-facing detail.

## Ground rules

- Never edit `~/.config/hypr/bindings.lua` or `~/.config/hypr/gestures.lua` without explicit user consent. Enabling the plugin does not touch those files. Copy or merge a snippet only after the user agrees, and tell them what will change before you write it.
- Back up any file in `~/.config/hypr` before you edit it.
- Never use sudo. Never edit `/usr/share/omarchy` or anything under `$OMARCHY_PATH`.
- Do not add `omarchy_default_gestures = false`. If an Omarchy migration already added it to `hyprland.lua`, leave it.
- Do not remove or unguard the `package.loaded["default.hypr.gestures"]` check in the gesture snippet. Unsetting a gesture Omarchy did not register is a config error on Omarchy 4.0, and skipping the unset breaks every swipe on 4.5.
- Do not bind Super+A. Omarchy uses it for Select all.

## Swipes and keys

Swipes, three fingers:

- Up opens the grid. It does not toggle closed.
- Down dismisses the grid. When the grid is already closed, down does nothing. It does not open the Omarchy menu or a console.
- Left moves to the previous workspace when the grid is closed, and pages the strip back toward All when the grid is open. The desktop workspace stays put while the grid is open.
- Right moves to the next workspace when the grid is closed, and pages the strip forward when the grid is open. The desktop workspace stays put while the grid is open.

On Omarchy 4.5 and edge, these four replace Omarchy's own three-finger swipes. Up stops opening the AI console, and down stops opening the Omarchy menu. Left and right still change workspace while the grid is closed.

Keys from `bindings.snippet.lua`:

- Super+N toggles the grid. Omarchy 4.6.1 does not use this chord. Super+Ctrl+N stays Network, and Super+Shift+N stays the editor.
- Escape dismisses the grid only while it is open, and passes through otherwise.
- Super+W and Super+Q close the selected card while the grid is open, and still close the focused window when the grid is closed.
- Super+Tab and Super+Shift+Tab page the strip while the grid is open, and still change workspace when the grid is closed.
- Super+Shift+1 through Super+Shift+9, and Super+Shift+0 for workspace 10, move the selected card while the grid is open, and still move the focused window when the grid is closed.

Grid-only keys come from the overlay, not from the binding snippet. Arrow keys move the selection, Enter focuses the selected window, typing filters by title, app, or workspace, and Backspace edits that filter.

Tell the user this list before you change their Hyprland config.

## Marker blocks

`gestures.snippet.lua` and `bindings.snippet.lua` each wrap the lines that belong in the user's config:

```lua
-- >>> timsonner.nitty-griddy
-- <<< timsonner.nitty-griddy
```

Add. After the user agrees, if the start marker is not already in the file, append the snippet's block, including both markers. If `~/.config/hypr/gestures.lua` does not exist, create it from the snippet. Keep the user's other gestures and binds. Hyprland keeps one gesture per fingers and direction. If the user already uses three fingers up, down, left, or right, ask which one wins before you continue. If the user already binds Super+N, Escape, Super+W, Super+Q, Super+Tab, Super+Shift+Tab, or Super+Shift+number, ask before you replace that chord.

Update. The plugin update refreshes the plugin folder only. If a snippet changed, show the user the new block and, after they agree, replace the existing marked block with the snippet's block. Do not edit lines outside the markers. Then reload and check `hyprctl configerrors`.

Remove. After the user agrees, delete from the start marker through the end marker, inclusive, and leave the rest of the file. Remove `require("hypr.gestures")` from `~/.config/hypr/hyprland.lua` only if nothing else lives in `gestures.lua`. Then reload.

Omarchy's Remove > Plugin menu (`omarchy plugin remove timsonner.nitty-griddy`) deletes the plugin folder only. The marked blocks stay in `~/.config/hypr`. Super+N does nothing once that folder is gone, so a reload with the bind still in place is not a Hyprland config error. Offer to delete the marked blocks and reload Hyprland.

## Install

1. Add and enable the plugin:

   ```sh
   omarchy plugin add https://github.com/timsonner/nitty-griddy --enable --yes
   ```

2. Gestures. Follow the marker-block steps above for `gestures.snippet.lua` and `~/.config/hypr/gestures.lua`. Only after the user agrees.
3. Make sure `~/.config/hypr/hyprland.lua` has `require("hypr.gestures")` once, after `require("default.hypr.omarchy")`. Stock Omarchy does not load that file.
4. Keys. Follow the marker-block steps above for `bindings.snippet.lua` and `~/.config/hypr/bindings.lua`. Only after the user agrees.
5. Reload and check:

   ```sh
   hyprctl reload
   hyprctl configerrors
   omarchy restart shell
   ```

   `hyprctl configerrors` must print nothing. "Previous UP shadows new UP" (or DOWN, LEFT, RIGHT) means an older copy of the gesture snippet is installed or another three-finger gesture comes first. Copy the current snippet again and reload.
6. Ask the user to swipe three fingers up and down, or press Super+N, to confirm the grid opens and closes.

## Update

```sh
omarchy plugin update timsonner.nitty-griddy
```

The update shows the user the diff and asks before it applies. It only refreshes the plugin folder. If `gestures.snippet.lua` or `bindings.snippet.lua` changed, offer to replace the marked blocks, and then repeat the reload and the `hyprctl configerrors` check. After an Omarchy upgrade from 4.0 to 4.5, or from stable to edge, check `hyprctl configerrors` for gesture errors.

## Uninstall

Follow the Uninstall section of README.md. Remove the marked blocks only, and keep the user's own gestures and binds. Remove `require("hypr.gestures")` only if nothing else lives in that file. Then:

```sh
omarchy plugin remove timsonner.nitty-griddy --yes
hyprctl reload
omarchy restart shell
```

If the user already removed the plugin from Omarchy's Remove > Plugin menu, the folder is gone. Offer to remove the marked blocks, then reload Hyprland and restart the shell.

## Changing this repo

- Run `./validate` and `omarchy plugin validate .` before you commit. Both must pass.
- Commit subjects are one plain sentence ending in a period, matching `git log`.
- Bump `version` in `manifest.json` for user-visible changes, and keep `description` within the marketplace limit.
- The marketplace listing is pinned to an approved commit. After merging, file the "Verify and publish a newer upstream commit" form on omacom/omarchy-plugin-marketplace with the merged SHA.
