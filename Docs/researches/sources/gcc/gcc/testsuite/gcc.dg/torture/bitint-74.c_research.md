# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-74.c

## Purpose
This PR `middle-end/117459` regression checks that `__builtin_assoc_barrier` preserves the intended grouping of `_BitInt(255)` addition. The expected result is simply `(b + c) + d` with no harmful reassociation.

## Important APIs/Data Structures
Globals `b`, `c`, and `d` are `_BitInt(255)`. `foo()` returns `__builtin_assoc_barrier(b + c) + d`.

## Control Flow
When `__BITINT_MAXWIDTH__ >= 255`, `main` initializes the three globals, calls `foo()`, and aborts unless the result matches the exact precomputed constant.

## Dependencies
The file depends on GCC’s `__builtin_assoc_barrier`, wide `_BitInt` addition, and standard C23 support.

## Integration Points
This is specifically aimed at middle-end reassociation optimizations. The builtin should block transformations that would otherwise legally reorder plain integer addition but accidentally mis-handle wide `_BitInt` codegen.

## Risks
If the barrier is ignored or lowered too early, later passes may reassociate or re-materialize the expression incorrectly. The fixed result constant catches such behavior.

## Test/Build Signals
Success signal: `foo()` returns the expected 255-bit sum. Build signal: the file is width-gated at 255 bits.
