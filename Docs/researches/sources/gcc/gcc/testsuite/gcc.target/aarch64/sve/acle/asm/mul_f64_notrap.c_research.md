# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_f64_notrap.c

## Purpose
This file is the non-trapping counterpart to the normal `f64` SVE multiply test. It validates that 64-bit floating-point multiply intrinsics still produce the expected `fmul` encodings when GCC is compiled with `-fno-trapping-math`.

## Important APIs/Data Structures
The tested APIs are `svmul_f64_m`, `svmul_f64_z`, `svmul_f64_x`, `svmul_n_f64_m`, `svmul_n_f64_z`, `svmul_n_f64_x`, and the overloaded `svmul_m`, `svmul_z`, `svmul_x` forms. `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD` build the actual functions. Data shapes include `svfloat64_t`, scalar `double`, predicate `p0`, and vector registers used as source and destination operands.

## Control Flow
The test matrix mirrors the regular `mul_f64.c` structure: vector-vector cases, scalar-register cases via `d4`, immediate values `1`, `0.5`, and `2`, plus `_m`, `_z`, and `_x` predicate modes. Tied and untied variants force GCC to prove whether it can use the destination directly or must seed it with `movprfx`. Fully-active `svptrue_b64` cases check the backend’s shortcut path when all lanes are enabled.

## Dependencies
The file depends on `test_sve_acle.h`, the leading DejaGnu option `{ dg-additional-options "-fno-trapping-math" }`, and the standard `check-function-bodies` footer. Those pieces together provide declarations, compilation mode, and assembly verification.

## Integration Points
This test links ACLE overload resolution with backend floating-point policy. It ensures that the non-trapping compile mode does not change the intended SVE multiply form or break the typed and overloaded spellings’ equivalence.

## Risks
Because the file is explicitly compiled with non-trapping semantics, optimizer changes may legalize different constant or predicate rewrites than in the default-mode test. The assembly matcher is also sensitive to register-tie decisions, so a harmless allocation change can still surface as a test failure.

## Test/Build Signals
Validation comes from `check-function-bodies` over 42 named functions. The expected instruction vocabulary is `fmul`, `fmov`, `mov`, `movprfx`, and `ptrue`.
