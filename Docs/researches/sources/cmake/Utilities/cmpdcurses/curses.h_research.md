# Research: sources/cmake/Utilities/cmpdcurses/curses.h

## Purpose
`curses.h` is the primary public header for the vendored PDCurses library. It defines feature macros, core scalar types, mouse/window/screen structs, attribute and ACS encodings, key codes, global variables, and the broad curses-compatible function prototype surface exported by `cmpdcurses`.

## Important APIs/Data Structures
- Build/version macros: `PDCURSES`, `PDC_BUILD`, `PDC_VER_MAJOR`, `PDC_VER_MINOR`, `PDC_VERDOT`.
- Core types:
  - `chtype`, `attr_t`, optional `cchar_t`
  - `PDC_VERSION`
  - `MOUSE_STATUS`, `MEVENT`
  - `WINDOW`
  - `PDC_PAIR`
  - `SCREEN`
- Global variables: `LINES`, `COLS`, `stdscr`, `curscr`, `SP`, `Mouse_status`, `COLORS`, `COLOR_PAIRS`, `TABSIZE`, `acs_map`, `ttytype`.
- Attribute encoding:
  - text bits `A_CHARTEXT`
  - attribute bits `A_ATTRIBUTES`
  - color bits `A_COLOR`
  - modifiers like `A_BOLD`, `A_REVERSE`, `A_UNDERLINE`, `A_ALTCHARSET`
- ACS and WACS macros for box-drawing and symbols.
- Huge function prototype surface covering:
  - standard curses APIs
  - wide-character APIs behind `PDC_WIDE`
  - ncurses-compatible and PDCurses-specific extensions
  - panel-independent helpers, clipboard hooks, key-modifier hooks
- Utility macros like `COLOR_PAIR`, `PAIR_NUMBER`, `getyx`, `getmaxyx`, and `getch()`.

## Control Flow
As a header, it mainly encodes the object model and calling conventions. The most important control-flow implication is how state moves through global `SCREEN *SP`, per-window `WINDOW` fields, and `chtype`-encoded cells. Functions throughout the implementation mutate `WINDOW` line buffers, changed-region markers, current cursor coordinates, and `SCREEN`-level mode flags according to this layout. Conditional compilation also branches the API surface substantially: `PDC_WIDE`, `PDC_DLL_BUILD`, `PDC_NCMOUSE`, `XCURSES`, and `PDC_RGB` all alter visible types or symbols.

## Dependencies
- Standard headers `stdarg.h`, `stddef.h`, `stdio.h`, and optionally `wchar.h` / `stdbool.h`.
- Platform/compiler feature macros established by the build.

## Integration Points
- All `cmpdcurses` source files include or indirectly depend on this header.
- Downstream project code that wants curses semantics on Windows includes this header and links to `cmpdcurses`.
- `curspriv.h` layers private internals on top of the public definitions here.

## Risks
- The header exposes internal `WINDOW` and `SCREEN` layouts publicly, so ABI compatibility is sensitive to field changes.
- `cchar_t` is aliased to `chtype`, which is simpler than some other curses implementations and may surprise portable callers.
- Many compatibility macros intentionally diverge from strict X/Open behavior; comments note non-conformance around distinct `WA_*` values.
- Global variables make the library stateful and non-reentrant by design.

## Test/Build Signals
- This header is the compile nexus for the entire PDCurses subtree; type or macro mistakes break many files immediately.
- Extensive portability notes embedded in comments imply the library is validated partly by API-compatibility expectations against X/Open, ncurses, and NetBSD variants.
- Conditional API blocks mean build matrix coverage across `PDC_WIDE`, DLL, mouse, and X11 options is important.
