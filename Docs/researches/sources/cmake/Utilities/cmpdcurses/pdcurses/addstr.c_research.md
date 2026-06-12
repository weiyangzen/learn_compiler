# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/addstr.c

## Purpose
`addstr.c` implements string output for the vendored PDCurses library by iterating over narrow or wide strings and feeding characters into `waddch`. It provides the standard curses family of `addstr`/`waddstr`/`mv*` entry points.

## Important APIs/Data Structures
- Core narrow routine: `waddnstr(WINDOW *win, const char *str, int n)`
- Wrappers:
  - `addstr`, `addnstr`, `waddstr`
  - `mvaddstr`, `mvaddnstr`, `mvwaddstr`, `mvwaddnstr`
- Wide-character equivalents under `PDC_WIDE`:
  - `waddnwstr`, `addwstr`, `addnwstr`, `waddwstr`
  - `mvaddwstr`, `mvaddnwstr`, `mvwaddwstr`, `mvwaddnwstr`
- Uses `PDC_mbtowc` for multibyte decoding when `PDC_WIDE` is enabled.

## Control Flow
`waddnstr` validates inputs, then loops until the string ends or the count limit is reached. In wide builds it converts the next multibyte sequence to a `wchar_t` with `PDC_mbtowc`; if conversion returns `<= 0`, the function stops early and returns `OK`. In non-wide builds it casts each byte to an unsigned `chtype`. Every decoded character is sent through `waddch`, so all cursor movement, wrapping, control-character handling, and background semantics are inherited from `addch.c`. The remaining functions are wrappers around the core path after selecting `stdscr` or moving the cursor.

## Dependencies
- `curspriv.h`
- `waddch`, `move`, `wmove`
- Optional multibyte conversion helpers declared in `curspriv.h`

## Integration Points
- This file is the standard string-to-character bridge for PDCurses.
- Locale-sensitive multibyte decoding only exists in wide builds, so downstream behavior depends on build flags and the conversion helper implementation.

## Risks
- In wide builds, invalid or incomplete multibyte input silently terminates processing with `OK` rather than surfacing an error.
- Because all writing funnels through `waddch`, large strings can trigger recursive control-character expansion, scrolling, and refresh side effects indirectly.
- The semantics of negative `n` as "write entire string" are implemented manually and must stay consistent across narrow and wide variants.

## Test/Build Signals
- Logging covers the wrapper entry points and arguments.
- Important tests include negative `n`, multibyte locale conversion behavior, error propagation from `waddch`, and equivalence between string and per-character output.
