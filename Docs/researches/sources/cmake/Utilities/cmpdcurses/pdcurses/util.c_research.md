# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/util.c

## Purpose
Collects small utility APIs: control-character display helpers, no-op compatibility hooks, output delay, wide-character cell packing/unpacking, and multibyte/wide conversion wrappers used elsewhere in the subsystem.

## Important APIs/Data Structures
Important functions are `unctrl()`, `delay_output()`, `getcchar()`, `setcchar()`, `wunctrl()`, `PDC_mbtowc()`, `PDC_mbstowcs()`, and `PDC_wcstombs()`. The conversion functions operate on plain strings and `cchar_t`/`chtype` bitfields rather than complex window state.

## Control Flow
`unctrl()` and `wunctrl()` convert a single character code into printable form, using `^?`/`^X` notation for control bytes. `delay_output()` delegates to `napms()`. Under `PDC_WIDE`, `getcchar()` can either report whether a cell contains a character or unpack its character, attribute, and color-pair fields; `setcchar()` performs the inverse packing. The string conversion helpers either call the C library multibyte routines or, under `PDC_FORCE_UTF8`, use a local simplified UTF-8 codec limited to the BMP.

## Dependencies
Depends on `napms()` from `kernel.c`, on curses attribute/color macros, and optionally on the standard multibyte conversion library. `PDC_FORCE_UTF8` materially changes the code path.

## Integration Points
`keyname.c`, `insstr.c`, `getstr.c`, and other wide-character-aware modules rely on these helpers. `setcchar()`/`getcchar()` also define how wide-character APIs map onto the underlying single-`chtype` storage model used across PDCurses.

## Risks
The UTF-8 codec is intentionally limited and does not handle combining characters or non-BMP code points correctly. `getcchar()`/`setcchar()` expose the implementation constraint that only one code point is stored per cell. Static return buffers in `unctrl()` and `wunctrl()` are reused across calls.

## Test/Build Signals
Tests should cover ASCII and control-character formatting, UTF-8 conversion with and without `PDC_FORCE_UTF8`, and round-tripping cell attributes/color pairs through `setcchar()`/`getcchar()`. Wide builds are meaningfully different from narrow ones here.
