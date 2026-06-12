# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/permute_2.c

## Purpose
This compile-only file extends the shuffle-recognition coverage to 256-bit fixed-size `uint16`, `float16`, and `bfloat16` vectors. It checks both `.d` and `.s` lane-group permutations so the backend proves it can spot wider and narrower ZIP/TRN/UZP opportunities.

## Important APIs/Data Structures
Important APIs are `vuint16`, `vfloat16`, `vbfloat16`, the `TESTS(TYPE)` macro, and generated functions like `vbfloat16_zip2_s` or `vuint16_uzp1_d`. The crucial data items are the explicit shuffle index lists handed to `__builtin_shufflevector`.

## Control Flow
Each generated function is single-expression and side-effect free. The expected control flow is just `ret` after the corresponding permute instruction, as recorded in the body comments.

## Dependencies
Dependencies are fixed-size SVE vector types via `arm_sve_vector_bits(256)`, `__builtin_shufflevector`, support for bfloat16 and float16 types, and little-endian lane ordering. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-options "-O -msve-vector-bits=256" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

## Integration Points
This file integrates builtin shuffle canonicalization with AArch64 instruction selection across multiple 16-bit element domains. It complements `permute_1.c` by broadening the type matrix and by adding `.s`-granularity patterns.

## Risks
The risk is mostly recognition drift: if the backend changes how it matches or rewrites shuffle masks, these exact one-instruction expectations may stop matching even when the result remains functionally correct.

## Test/Build Signals
Test signals are compile-only `check-function-bodies` scans with many generated ZIP/TRN/UZP expectations. File directives: { dg-options "-O -msve-vector-bits=256" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

