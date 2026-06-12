# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-shuf-fp.c

## Purpose
This file checks that `__builtin_shuffle` over floating-point vectors lowers to the expected word-shuffle instruction in a LASX-enabled build.

## Important APIs/Data Structures
- Vector typedef shorthand `#define V __attribute__ ((vector_size (16)))`.
- Global vectors `int a V; float b V; float c V; float d V;`.
- Function `test` computes `d = __builtin_shuffle(b, c, a);`.

## Control Flow
- There is a single straight-line assignment in `test`.
- The integer mask vector `a` controls element selection from `b` and `c`.

## Dependencies
- `-mlasx -O3`.
- GCC generic vector extension and `__builtin_shuffle`.

## Integration Points
- Exercises generic vector builtin lowering under a LASX build, even though the vectors here are 128-bit wide.
- Helps ensure the backend picks native shuffle support instead of scalarizing.

## Risks
- The file only checks for one instruction mnemonic and does not confirm the exact shuffle semantics.
- Because vector size is 16 bytes, the interplay between LSX-width operations and LASX-enabled compilation is implicit.

## Test/Build Signals
- `scan-assembler "vshuf\\.w"`.
- Compile-only.
