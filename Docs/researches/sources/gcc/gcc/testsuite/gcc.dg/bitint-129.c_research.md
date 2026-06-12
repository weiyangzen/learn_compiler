# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-129.c

## Purpose
Checks reinterpretation of a zero-initialized `_BitInt(1024)` local as `_BitInt(257)` under `-fno-strict-aliasing`.

## Important APIs/Data Structures
Function `foo()` creates `_BitInt(1024) b = 0;` and returns `*(_BitInt(257) *)&b;` with a fallback dummy global when the width is unavailable.

## Control Flow
Single return path.

## Dependencies
Requires `-O2 -fno-strict-aliasing` and `__BITINT_MAXWIDTH__ >= 1024` for the active path.

## Integration Points
Exercises backend load extraction from a much wider object and relies on disabled strict aliasing to isolate the issue from TBAA concerns.

## Risks
Large-mode subloads can trigger wrong byte-order or mode-size assumptions.

## Test/Build Signals
Compile-only signal.
