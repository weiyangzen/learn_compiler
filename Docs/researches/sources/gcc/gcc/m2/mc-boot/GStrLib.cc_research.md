# Research: sources/gcc/gcc/m2/mc-boot/GStrLib.cc

## Purpose
`GStrLib.cc` implements the core bounded-string helpers used throughout the generated runtime: concatenation, comparison, length, copying, substring search, and whitespace trimming.

## Important APIs/Data Structures
Exports include `StrLib_StrConCat`, `StrLess`, `StrEqual`, `StrLen`, `StrCopy`, `IsSubString`, and `StrRemoveWhitePrefix`. The only internal helper is `IsWhite`, which treats space and tab as removable prefix whitespace.

## Control Flow
Every routine first copies incoming unbounded-array parameters into local C arrays. `StrConCat` copies `a` to `c`, then appends `b` until the destination fills. `StrLess` performs lexicographic comparison with length tie-breaking. `StrEqual` walks both strings until a difference or a nul is reached. `StrCopy` truncates silently if needed. `IsSubString` scans `a` for a matching run of `b`. `StrRemoveWhitePrefix` skips leading spaces/tabs, then copies the remainder into the destination.

## Dependencies
The implementation depends only on `GASCII`.

## Integration Points
This is one of the most widely reused utility layers in the subset. `GM2RTS`, `GPushBackInput`, `GNumberIO`, and `GStrCase` all depend on it for length, copying, trimming, or comparison behavior.

## Risks
All routines assume nul-terminated content within the provided bounds. Truncation is silent. `StrRemoveWhitePrefix` only strips spaces and tabs, not other ASCII whitespace. Most notably, `StrLib_IsSubString` checks `if (LengthA > LengthB)` instead of `>=`, so equal strings are never considered substrings, which looks like a real semantic bug.

## Test/Build Signals
The module has empty init/fini hooks and no assertions. High-value tests include exact-fit copies, equal-string substring checks, embedded-nul handling, and comparison/trimming edge cases.
