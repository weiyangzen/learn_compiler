# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/instr.c

## Purpose
Extracts plain text from window cells, discarding attributes. It provides both narrow and wide string readers starting at the current cursor position.

## Important APIs/Data Structures
The main work happens in `winnstr()` and, under `PDC_WIDE`, `winnwstr()`. The implementation reads from `win->_y[win->_cury]` and masks each cell with `A_CHARTEXT`.

## Control Flow
In non-wide builds, `winnstr()` validates inputs, clamps the count to the remaining width, copies only the character bits from consecutive cells into the destination buffer, null-terminates, and returns the number of characters copied. In wide builds, narrow functions convert the result of `winnwstr()` using `PDC_wcstombs()`, while wide APIs read directly from the row and null-terminate a `wchar_t` buffer. Wrapper routines optionally move the cursor first and either return the count or normalize success to `OK`.

## Dependencies
Relies on `move()`/`wmove()` wrappers, `A_CHARTEXT`, and, in wide builds, `PDC_wcstombs()`. It shares its row-slice semantics with `inchstr.c` but strips attributes.

## Integration Points
This file is the text-only extraction counterpart to `inch.c`/`inchstr.c` and is a likely building block for application-level parsing or display logic. It also provides the input line used by some caller-side parsing before `scanw()`-style conversion.

## Risks
Wrapper functions like `winstr()` compute `win->_maxx` before null delegation, so null misuse can fault earlier than the core guard. Full-width wrappers pass `win->_maxx` rather than remaining width, relying on `winnstr()` to clamp. Wide/narrow builds return different internal paths, so conversion edge cases depend on locale or `PDC_FORCE_UTF8`.

## Test/Build Signals
Coverage should verify attribute stripping, right-edge clamping, correct return counts for `*nstr` APIs, and wide/narrow parity. The file’s return conventions differ between the raw count-returning and `OK`-normalizing wrappers and should be asserted explicitly.
