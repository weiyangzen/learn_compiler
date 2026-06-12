# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/permute_1.c

## Purpose
This compile-only file checks that simple `__builtin_shufflevector` patterns on 256-bit fixed-size SVE `int32` and `float32` vectors collapse to the expected `zip`, `trn`, and `uzp` instructions operating on `.d` lanes. It is a direct instruction-selection test for permutation recognition.

## Important APIs/Data Structures
Important APIs are the local typedefs `vint32` and `vfloat32`, the macro `TESTS(TYPE)`, and the generated functions such as `vint32_zip1_d` and `vfloat32_trn2_d`. The key data structure is the shuffle index list passed to `__builtin_shufflevector`.

## Control Flow
There is no dynamic control flow. Each generated function returns one shuffle expression; the DejaGNU body comments define which single SVE permute instruction should implement it.

## Dependencies
Dependencies are fixed-size SVE vector types via `arm_sve_vector_bits(256)`, `__builtin_shufflevector`, and little-endian code generation for the expected lane order. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-options "-O -msve-vector-bits=256" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

## Integration Points
This file integrates the front end’s vector shuffle representation with the AArch64 back end’s pattern recognizer for ZIP/TRN/UZP instructions. It forms the 32-bit element-width member of the wider `permute_*` family.

## Risks
Because the oracle expects exact instruction mnemonics, backend improvements that choose an equivalent but different lowering would require updating the test. Endianness matters as well, so the file is explicitly gated to `le`.

## Test/Build Signals
Test signals are compile-only body scans under `-O -msve-vector-bits=256` with one regex block per generated function. File directives: { dg-options "-O -msve-vector-bits=256" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

