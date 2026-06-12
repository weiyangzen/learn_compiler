# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/color.c

## Purpose
Owns color-system startup and color-pair bookkeeping for PDCurses. It initializes global color limits, tracks pair definitions in `SP->atrtab`, supports default-color emulation, and exposes ncurses-style helper APIs like `alloc_pair()` and `find_pair()`.

## Important APIs/Data Structures
Key entry points are `start_color()`, `init_pair()`, `pair_content()`, `init_color()`, `color_content()`, `use_default_colors()`, `assume_default_colors()`, `alloc_pair()`, `find_pair()`, `free_pair()`, and `PDC_set_line_color()`. Important state includes globals `COLORS`, `COLOR_PAIRS`, `default_colors`, `first_col`, `allocnum`, plus the `SCREEN` fields `color_started`, `orig_attr`, `orig_fore`, `orig_back`, `dirty`, `line_color`, and the `PDC_PAIR` table.

## Control Flow
`start_color()` validates the screen, enables color mode, delegates blink/palette setup to backend hooks, optionally activates default colors from environment, and resets the attribute table. Pair creation goes through `_init_pair_core()`, which normalizes `-1` colors, updates reuse age via `count`, and marks `curscr->_clear` if an existing pair changes. Query helpers read `SP->atrtab`, while allocation helpers either locate an existing pair or evict the oldest initialized pair.

## Dependencies
Depends on `SP`, `curscr`, `PDC_set_blink()`, `PDC_init_color()`, `PDC_color_content()`, and `PDC_can_change_color()`, so this file bridges frontend curses APIs and backend color capabilities. It also reads environment variables with `getenv()`.

## Integration Points
Every rendering path that interprets `COLOR_PAIR()` depends on this table being initialized correctly. `napms()` in `kernel.c` checks `SP->dirty`, which `init_color()` sets to force palette-sensitive redraws. Backend display code later queries pair contents through `pair_content()`.

## Risks
Most APIs assume `SP` is initialized; some functions like `pair_content()` do not explicitly null-check `SP` before dereferencing `SP->atrtab`. Pair zero is treated specially for default colors, and callers that expect portable `init_pair(0, ...)` behavior need to go through `assume_default_colors()`. The global `allocnum` is monotonic and could eventually wrap on extremely long runtimes, affecting oldest-pair selection.

## Test/Build Signals
Build behavior varies with backend palette support and environment variable `PDC_ORIGINAL_COLORS`. Good tests cover default-color normalization, redefining an existing pair causing a clear, `alloc_pair()` eviction order, and fallback `color_content()` values on platforms without mutable palettes.
