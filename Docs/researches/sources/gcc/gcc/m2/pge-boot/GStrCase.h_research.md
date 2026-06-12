# Research: sources/gcc/gcc/m2/pge-boot/GStrCase.h

## Purpose
This header declares the case-conversion helpers used by gm2 bootstrap code. It provides both whole-string and single-character transformations.

## Important APIs/Data Structures
The API surface is `StrCase_StrToUpperCase`, `StrCase_StrToLowerCase`, `StrCase_Cap`, and `StrCase_Lower`. There are no exported data structures beyond the shared `PROC` compatibility boilerplate.

## Control Flow
The contract is straightforward: callers provide bounded destination storage for the string routines and receive transformed output in place. Character-level calls return a converted byte directly.

## Dependencies
The header depends only on `stdbool.h` and the generated linkage macros. It does not require consumers to include string or libc headers.

## Integration Points
Other modules such as lexical analyzers can include this header to normalize text while remaining inside the gm2 runtime API surface. The paired implementation in `GStrCase.cc` provides ASCII semantics.

## Risks
Nothing in the header communicates that the implementation is ASCII-only and not locale-aware. Callers also need to size the destination correctly because the API uses explicit destination buffers rather than dynamic strings.

## Test/Build Signals
Header validation is mostly ABI stability. Runtime tests should confirm that string output is NUL-terminated when room exists and that character conversion leaves non-letters unchanged.
