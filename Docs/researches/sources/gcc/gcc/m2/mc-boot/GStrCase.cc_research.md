# Research: sources/gcc/gcc/m2/mc-boot/GStrCase.cc

## Purpose
`GStrCase.cc` implements ASCII case conversion for both single characters and whole bounded strings.

## Important APIs/Data Structures
It exports `StrCase_StrToUpperCase`, `StrCase_StrToLowerCase`, `StrCase_Cap`, and `StrCase_Lower`. There is no persistent state; only local buffers and index variables are used.

## Control Flow
The string routines copy the incoming unbounded-array arguments to local buffers, compute source length via `StrLib_StrLen`, then walk the source until the end or the destination limit while applying `Cap` or `Lower`. The character routines perform simple range tests on `'a'..'z'` and `'A'..'Z'`.

## Dependencies
This file depends on `GASCII` and `GStrLib`.

## Integration Points
It is a utility layer for any runtime or translated code that needs case normalization without pulling in locale-aware libc behavior. The use of `StrLib_StrLen` keeps it consistent with the runtime’s bounded-string conventions.

## Risks
Behavior is strictly ASCII-based and locale-insensitive. The destination length logic reserves space for a terminating nul, which is safe, but callers must still size the destination explicitly and accept silent truncation when it is too small.

## Test/Build Signals
There are no assertions or self-tests. Relevant runtime checks are mixed-case strings, punctuation preservation, empty strings, and destination buffers at exact-length boundaries.
