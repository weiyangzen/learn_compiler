# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/insstr.c

## Purpose
Builds string insertion by repeatedly calling the character insertion primitive from `insch.c`. It supports bounded and unbounded insertion, move-based variants, and wide-character entry points.

## Important APIs/Data Structures
Core routine is `winsnstr()`, with `winsstr()`, `insnstr()`, and wide-character `wins_nwstr()` wrappers. It does not manage window storage directly; instead it delegates to `winsch()` for each inserted character.

## Control Flow
`winsnstr()` validates inputs, computes the effective insertion length, and then inserts characters in reverse order so the final on-screen string preserves caller order after repeated single-cell insertions at a fixed cursor position. Under `PDC_WIDE`, it first decodes up to 512 bytes of multibyte input into a temporary `wchar_t` array and then inserts those wide characters in reverse.

## Dependencies
Depends primarily on `winsch()`, plus `move()`/`wmove()` for coordinate wrappers and conversion helpers `PDC_mbtowc()` when `PDC_WIDE` is enabled. `strlen()` is used to bound input.

## Integration Points
This module is a higher-level editing helper over `insch.c` and inherits all of its attribute/background and control-character behavior. It is useful anywhere text insertion must push existing row content rightward rather than overwrite.

## Risks
Reverse-order insertion is correct but non-obvious; any future maintenance that changes cursor advancement in `winsch()` could break the algorithm. The wide path caps conversion at 512 code units and stops on decode failure without surfacing partial-conversion details. Because insertion is per-character, large strings have O(n^2) row-shift cost.

## Test/Build Signals
Useful tests include bounded insertion lengths, multibyte decoding under `PDC_WIDE`, insertion of strings containing tabs/control bytes, and preservation of final string order. Performance-sensitive builds should also be aware of the repeated `winsch()` cost profile.
