# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/struct_1_128.c

## Purpose
This runtime test is the main `struct_1_*` aggregate-PCS exerciser at 128-bit SVE width. It builds a moderately complex structure containing eight fixed-size SVE integer vectors and four predicates, then validates that the structure is returned and passed correctly through many register-placement scenarios.

## Important APIs/Data Structures
Important items are `struct pst1`, the helper macros from `struct.h`, the hand-written `ASM_FUNCTION` stubs such as `make_pst1_asm` and `passthru_pst1_x0_*`, and the validators `test_vl`, `test_pst1`, and the `consume_*` functions. The structure contents intentionally encode distinct lane patterns and predicate lengths so misplacement is obvious.

## Control Flow
Control flow is mostly a deterministic test script. `main` creates golden predicate patterns, calls the asm and C producers, passes the structure through x-register, z-register, and stack-based paths, then uses `CLEANSE` before each call to ensure the observed success comes from ABI correctness rather than leftover register contents. Each validator aborts immediately on the first mismatch.

## Dependencies
Dependencies are `struct.h`, AArch64 hardware support for `aarch64_sve128_hw`, little-endian execution, SVE intrinsics such as `svptest_any`, and the runtime availability of `.variant_pcs` assembly stubs. Includes: struct.h. Directives: { dg-do run { target { aarch64_sve128_hw } } }; { dg-require-effective-target aarch64_little_endian }; { dg-options "-msve-vector-bits=128" }

## Integration Points
This file is a direct integration test between GCC’s fixed-size SVE aggregate classification rules and user-visible function calling sequences. The thin wrapper files `struct_1_256.c`, `struct_1_512.c`, `struct_1_1024.c`, and `struct_1_2048.c` reuse this exact body at other vector widths.

## Risks
The test is width-sensitive and endianness-sensitive. Any change in aggregate classification, stack alignment, or how `.variant_pcs` functions load or return predicate members will surface as an abort, but the same strictness also means low-level ABI evolution requires test updates.

## Test/Build Signals
Test signals are `dg-do run` on `aarch64_sve128_hw`, little-endian gating, `-msve-vector-bits=128`, and many abort-based semantic checks covering register and stack passing paths. File directives: { dg-do run { target { aarch64_sve128_hw } } }; { dg-require-effective-target aarch64_little_endian }; { dg-options "-msve-vector-bits=128" }

