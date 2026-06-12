# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/termattr.c

## Purpose
Exposes terminal capability and control-character query APIs. In PDCurses these are mostly fixed-value adapters over current screen state rather than dynamic terminfo lookups.

## Important APIs/Data Structures
Key functions are `baudrate()`, `erasechar()`, `killchar()`, `wordchar()`, `longname()`, `termattrs()`, `term_attrs()`, and `termname()`, plus wide-character `erasewchar()`/`killwchar()`. They read global `ttytype` and `SP->termattrs`.

## Control Flow
Most functions simply return constants or fields: baudrate returns `INT_MAX`, erase/kill/word return fixed control characters, `longname()` slices `ttytype` past the `"pdcurses|"` prefix, and term-attribute queries return `SP->termattrs` when available. Wide-character variants validate output pointers and write the matching control code.

## Dependencies
Depends on `ttytype` being initialized by `initscr.c` and on `SP->termattrs` being set by the platform backend. It uses standard headers for `INT_MAX`.

## Integration Points
Input editing code in `getstr.c` conceptually aligns with the erase/kill/word control values returned here. Backend capability setup determines what `termattrs()` exposes to callers and to display logic.

## Risks
Several APIs emulate portability rather than reflecting a real terminal database, so callers expecting environment-specific erase/kill characters or real baud rates will not get them. `longname()` assumes `ttytype` follows the `pdcurses|...` layout established during initialization.

## Test/Build Signals
Tests should confirm returned control characters match the editing routines and that `termattrs()` tracks backend-supported attributes. Wide-character output-pointer validation is another small but useful regression check.
