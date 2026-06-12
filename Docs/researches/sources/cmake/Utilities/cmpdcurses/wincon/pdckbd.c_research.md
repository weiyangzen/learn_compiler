# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdckbd.c

## Purpose
This file is the Windows console keyboard and mouse input adapter for the WinCon PDCurses backend. It translates `INPUT_RECORD` events from `ReadConsoleInput` into curses-facing key codes, mouse events, modifier flags, and resize notifications.

## Important APIs/Data Structures
- `INPUT_RECORD save_ip`: cached console event currently being decoded.
- `MOUSE_STATUS old_mouse_status`: previous mouse state used to detect changes, clicks, and motion.
- `KPTAB kptab[]` and `ext_kptab[]`: translation tables from Windows virtual-key codes and modifier states to curses key codes.
- `PDC_set_keyboard_binary(bool)`: toggles `ENABLE_PROCESSED_INPUT` on the input handle.
- `PDC_check_key()`: reports whether cached or queued input exists.
- `_get_key_count()`: filters console key events and derives repeat counts.
- `_process_key_event()`: maps one key event to a curses code and updates `SP->key_code` and `SP->key_modifiers`.
- `_process_mouse_event()`: maps console mouse events into `SP->mouse_status`.
- `PDC_get_key()`: main dispatcher for key, mouse, and resize events.

## Control Flow
`PDC_get_key()` is the entry point. If no repeats are pending, it reads one console event into `save_ip`, decrements the cached event count, and decides whether to process it as mouse, window-size, or key input. Key events first pass through `_get_key_count()`, which filters lock keys, defers pure modifier reporting until key-up, and suppresses dead keys. `_process_key_event()` then derives modifier flags, distinguishes printable characters from functional keys, handles enhanced keys, and selects the final code from either `kptab` or `ext_kptab`.

Mouse events flow through `_process_mouse_event()`, which special-cases vertical and horizontal wheel input, otherwise classifies the event as press, double-click, or move. It optionally peeks ahead to collapse press-then-release into click events, compares the new state against `old_mouse_status`, annotates button changes with shift/control/alt state, and returns `KEY_MOUSE`. Window-size events only emit `KEY_RESIZE` when dimensions differ from `LINES` and `COLS` and the resize flag is not already set.

## Dependencies
- `pdcwin.h` for Win32 declarations, PDCurses globals, and `SP`.
- Win32 console APIs such as `ReadConsoleInput`, `PeekConsoleInput`, `GetConsoleMode`, `SetConsoleMode`, `GetNumberOfConsoleInputEvents`, `FlushConsoleInputBuffer`, `MapVirtualKey`, and `GetKeyState`.
- PDCurses macros and constants from `curspriv.h`, including `KEY_*`, `BUTTON_*`, `PDC_MOUSE_*`, `PDC_KEY_MODIFIER_*`, `LINES`, and `COLS`.

## Integration Points
- Consumes `pdc_con_in` created in the screen setup layer.
- Updates shared curses process state through `SP->key_code`, `SP->key_modifiers`, `SP->mouse_status`, `SP->resized`, and `SP->mouse_wait`.
- Cooperates with `PDC_mouse_set()` and console mode setup in `pdcscrn.c`.
- Resize notifications feed higher-level curses resize handling through `KEY_RESIZE`.

## Risks
- Behavior depends on Windows console semantics for modifier keys, enhanced keys, and locale-specific dead-key generation, so edge cases vary by keyboard layout.
- Click detection relies on a timed peek and can race with incoming events or user-configured `mouse_wait`.
- The translation tables are dense and hand-maintained; an incorrect entry would silently mis-map key combinations.
- The code decrements `event_count` optimistically after reads, so stale counts are possible if console state changes unexpectedly outside this layer.

## Test/Build Signals
- No standalone tests are present in this file.
- Build success depends on Win32 console headers and the surrounding PDCurses definitions compiling cleanly.
- Runtime smoke signals are straightforward: printable keys, function keys, modifier-only events, mouse clicks/wheel motion, and terminal resize should all translate into expected curses events.
