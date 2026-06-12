# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/keyname.c

## Purpose
Maps curses key codes to printable symbolic names and reports whether a key code is recognized. It centralizes the string table for `KEY_*` names used by diagnostics or application introspection.

## Important APIs/Data Structures
Public APIs are `keyname()`, `has_key()`, and under `PDC_WIDE`, `key_name()`. The core data structure is the static `names[]` table aligned with the order of key definitions in `curses.h`.

## Control Flow
`keyname()` checks whether the key is plain ASCII, a recognized special key, or unknown. ASCII values are rendered through `unctrl()`, special keys index into `names[]` by subtracting `KEY_MIN`, and unknowns return `"UNKNOWN KEY"`. `has_key()` performs a simple inclusive range check against `KEY_MIN`/`KEY_MAX`.

## Dependencies
Depends on `unctrl()` from `util.c`, on `KEY_MIN`/`KEY_MAX` ordering from headers, and on the static guarantee that the table order matches `curses.h`. `string.h` is used for `strcpy()` into the return buffer.

## Integration Points
This is mainly used by application code, debugging, and possibly trace output when interpreting input events. Its correctness is coupled tightly to the key definitions used by `getch.c` and the backend key translator.

## Risks
The string table must stay exactly aligned with `curses.h`; any divergence silently mislabels keys. The return buffer is static and reused across calls, so callers cannot retain it across concurrent or nested use without copying.

## Test/Build Signals
A good regression suite should verify representative ASCII control characters, function keys, mouse/resize codes, and unknown values. `PDC_WIDE` only adds a cast-through wrapper, so the main risk remains table/header synchronization.
