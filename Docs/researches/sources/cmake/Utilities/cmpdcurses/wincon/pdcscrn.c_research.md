# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdcscrn.c

## Purpose
This file owns WinCon screen lifecycle for the PDCurses backend: opening console handles, switching screen buffers, restoring shell state, resizing the console, and reading or updating console color tables.

## Important APIs/Data Structures
- Global handles: `std_con_out`, `pdc_con_out`, and `pdc_con_in`.
- Color mapping state: `PDCCOLOR pdc_color[PDC_MAXCOL]`, `realtocurs`, `ansitocurs`, `pdc_curstoreal`, `pdc_curstoansi`, `pdc_oldf`, `pdc_oldb`, `pdc_oldu`.
- Backend mode flags: `pdc_conemu`, `pdc_wt`, `pdc_ansi`, `pdc_quick_edit`, `old_console_mode`, `is_nt`.
- `console_info` and `console_infoex`: structures used to read/write color tables and console attributes through either the documented InfoEx API or the older `WM_SETCONSOLEINFO` path.
- `PDC_scr_open()`, `PDC_scr_close()`, `PDC_scr_free()`: lifecycle entry points.
- `PDC_resize_screen()`, `PDC_reset_prog_mode()`, `PDC_reset_shell_mode()`: buffer and mode transitions.
- `PDC_color_content()` and `PDC_init_color()`: color query/update hooks.

## Control Flow
`PDC_scr_open()` initializes color lookup arrays, acquires standard console handles, rejects redirected input, detects environment-specific console capabilities (`WT_SESSION`, `ConEmuANSI`), snapshots the original console buffer and input mode, and optionally creates a private screen buffer unless `PDC_RESTORE_SCREEN=0`. It installs exception and control-break handlers, sets terminal capability flags in `SP`, probes `ENABLE_LVB_GRID_WORLDWIDE`, activates program mode, and dynamically resolves `GetConsoleScreenBufferInfoEx` and `SetConsoleScreenBufferInfoEx`.

Cleanup is split between `PDC_scr_close()` and `PDC_scr_free()`. Close restores cursor visibility, shell mode, and cursor placement; free closes any alternate buffer and unregisters the exception and Ctrl handler hooks. Resizing goes through `_fit_console_window()` to find an acceptable window rectangle before `SetConsoleScreenBufferSize` and `SetConsoleActiveScreenBuffer` are applied. Color operations route through `_get_colors()`: if InfoEx APIs exist, the file uses the documented structure; otherwise it populates `console_info` from registry and sends the undocumented `WM_SETCONSOLEINFO` message to the console owner window.

## Dependencies
- `pdcwin.h` and the shared PDCurses global `SP`.
- Win32 console APIs, registry APIs, process APIs, and exception/control handlers.
- Environment variables `WT_SESSION`, `ConEmuANSI`, `PDC_RESTORE_SCREEN`, and `PDC_PRESERVE_SCREEN`.
- External PDCurses helpers such as `PDC_mouse_set()`, `PDC_flushinp()`, `PDC_gotoyx()`, `PDC_get_rows()`, and `PDC_get_columns()`.

## Integration Points
- Supplies the input/output handles consumed by the rest of the WinCon backend.
- Sets `SP` fields that describe terminal capabilities, original colors, mouse timing, and restoration policy.
- Exposes color mutability behavior consumed by attribute rendering and `PDC_set_blink()`.
- Handles process crash and Ctrl+C/Ctrl+Break recovery so the surrounding application leaves the console in a usable state.

## Risks
- The fallback color-update path uses undocumented console messaging and registry-derived state, which is brittle across Windows versions.
- Screen restoration depends on environment variables and alternate-buffer creation succeeding; fallback behavior differs between standard and private buffers.
- The code assumes redirection is unsupported and exits the process if input is not a console character device.
- Dynamic detection of InfoEx APIs and VT-like environments makes behavior platform-sensitive and hard to reason about without runtime coverage.

## Test/Build Signals
- No dedicated test harness exists in this file.
- Build signals are Win32-only: the file requires console, registry, and process APIs plus PDCurses globals.
- Runtime validation signals include successful alternate-buffer switching, restore-on-exit behavior, resize correctness, and color query/update parity across classic console, ConEmu, and Windows Terminal cases.
