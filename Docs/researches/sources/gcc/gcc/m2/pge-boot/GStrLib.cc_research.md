# Research: sources/gcc/gcc/m2/pge-boot/GStrLib.cc

## Purpose
This file implements core fixed-buffer string utilities for the gm2 bootstrap runtime. It covers concatenation, comparison, length, copy, substring search, and leading-whitespace trimming.

## Important APIs/Data Structures
Public exports are `StrLib_StrConCat`, `StrLib_StrLess`, `StrLib_StrEqual`, `StrLib_StrLen`, `StrLib_StrCopy`, `StrLib_IsSubString`, and `StrLib_StrRemoveWhitePrefix`. There is one private helper, `IsWhite`, which treats only space and tab as whitespace.

## Control Flow
Most routines first copy Modula-2 unbounded-array inputs into local C arrays, then run simple loops over NUL-terminated content and explicit high bounds. `StrConCat` copies the left input, appends as much of the right input as fits, and NUL-terminates when possible.

## Dependencies
The implementation depends on `GASCII.h` for ASCII constants and on standard `memcpy`. It does not rely on dynamic allocation or other runtime services.

## Integration Points
This module underpins higher-level utilities such as `StrCase` and likely other generated code that needs deterministic fixed-buffer string behavior. The API style matches the rest of the bootstrap library’s unbounded-array translation conventions.

## Risks
Whitespace logic is intentionally narrow and does not handle all ASCII whitespace. `IsSubString` returns true only when `LengthA > LengthB`, so equal strings are not considered substrings here, which may or may not match caller expectations.

## Test/Build Signals
Tests should cover truncation edges, equal-length substring cases, lexical comparison ordering, and NUL termination when the destination is exactly full. Because there is no heap usage, failures are likely to be logic bugs rather than resource bugs.
