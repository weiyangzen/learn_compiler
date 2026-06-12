# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdcsetsc.c

## Purpose
This file implements small screen-control hooks for the WinCon backend: cursor visibility, console title changes, blink-mode toggling, and the backend's limited bold handling.

## Important APIs/Data Structures
- `PDC_curs_set(int)`: maps curses visibility levels to `CONSOLE_CURSOR_INFO`.
- `PDC_set_title(const char *)`: sets the console title using ANSI or wide Win32 entry points.
- `PDC_set_blink(bool)`: updates curses blink capability state and related console/color behavior.
- `PDC_set_bold(bool)`: reports that true bold is unsupported in this backend.
- Shared state from `SP`, `pdc_con_out`, `pdc_conemu`, `pdc_last_blink`, and `PDC_can_change_color()`.

## Control Flow
`PDC_curs_set()` reads the current cursor info, maps the requested visibility into Win32 cursor flags and size, writes the new cursor state, and returns the previous curses visibility. `PDC_set_title()` just converts to wide characters when `PDC_WIDE` is enabled and then calls the corresponding `SetConsoleTitle` function.

`PDC_set_blink()` is the main policy function. When colors are active, it recalculates `COLORS`, attempts to enable VT or LVB behavior depending on console capability, and then toggles `A_BLINK` inside `SP->termattrs`. Enabling blink records a fresh `pdc_last_blink` timestamp; disabling blink forces a redraw through `PDC_blink_text()`. `PDC_set_bold()` declines requests for a distinct bold mode by returning `ERR` only when bold-on is requested.

## Dependencies
- `pdcwin.h` and PDCurses global state.
- Win32 console APIs `GetConsoleCursorInfo`, `SetConsoleCursorInfo`, `SetConsoleTitleA`, and `SetConsoleTitleW`.
- `PDC_mbstowcs()`, `PDC_can_change_color()`, and `PDC_blink_text()` from the wider backend.

## Integration Points
- Cursor visibility changes interact with screen open/close in `pdcscrn.c`.
- Blink mode affects `PDC_napms()` in `pdcutil.c`, which periodically triggers `PDC_blink_text()`.
- Color count changes here influence how higher layers interpret `COLORS` and blink-vs-bright-background behavior.

## Risks
- The VT/LVB mode writes use literal bit masks, so readability and portability are weak.
- `PDC_set_bold()` effectively exposes a partial API contract: callers can disable bold semantics but not enable a true bold mode.
- Blink behavior depends on console capability detection done elsewhere, so wrong capability flags can cause misleading `COLORS` values.

## Test/Build Signals
- No direct tests are present.
- Build validation is mainly that Win32 cursor/title APIs and PDCurses globals resolve.
- Runtime checks should cover cursor visibility transitions, title updates in wide and narrow builds, blink attribute toggling, and the expected `ERR` result for `PDC_set_bold(true)`.
