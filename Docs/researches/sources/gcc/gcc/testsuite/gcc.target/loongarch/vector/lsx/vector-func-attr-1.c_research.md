# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/vector-func-attr-1.c

## Purpose
This file checks that disabling LASX for a function does not prevent GCC from still using LSX vector operations when compiling a simple vector add. It specifically covers function-level target attribute handling.

## Important APIs/Data Structures
The vector type is `v4i32`, defined with `vector_size(16)` and `aligned(16)`. Globals `a`, `b`, and `c` are declared externally, `test` performs `a = b + c`, and the key control annotation is either `__attribute__ ((target ("no-lasx")))` or the pragma-based alternative.

## Control Flow
There is one function, `test`, with a single vector addition statement. The remainder of the file is target-attribute setup and the final assembler scan for `vadd.w`.

## Dependencies
The file depends on vector language extensions and the testsuite harness. It is compiled with `-O2 -mlsx`, and it optionally changes behavior if `TEST_TARGET_PRAGMA` is defined by an includer.

## Integration Points
This test checks attribute/pragma handling in GCC's target-option machinery and how those options feed the LSX/LASX backend decision. It ensures that removing LASX availability does not accidentally disable the smaller LSX ISA needed for 128-bit vectors.

## Risks
The test only checks for one resulting instruction and does not inspect broader option-state interactions. If future backend policy changes use a different but valid instruction sequence, the scan may need adjustment.

## Test/Build Signals
The file is compile-only. The expected signal is that assembly still contains `vadd.w`.
