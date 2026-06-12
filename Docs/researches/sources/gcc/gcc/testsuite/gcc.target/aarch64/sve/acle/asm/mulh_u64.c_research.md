# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_u64.c

## Purpose
This file tests unsigned 64-bit SVE high-half multiply lowering. Its job is to verify correct `umulh` selection across the supported intrinsic spellings and predicate modes.

## Important APIs/Data Structures
Important APIs are `svmulh_u64_m`, `svmulh_u64_z`, `svmulh_u64_x`, `svmulh_n_u64_m`, `svmulh_n_u64_z`, `svmulh_n_u64_x`, and overloaded `svmulh_m`, `svmulh_z`, `svmulh_x`. The harness uses `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. Key data structures are `svuint64_t` and scalar `uint64_t`.

## Control Flow
The file exercises vector-vector, scalar-register, and immediate `11` forms under `_m`, `_z`, and `_x` predication. Tied and untied destination patterns are all encoded in the regex comments, so `movprfx` placement and operand ordering become observable behavior.

## Dependencies
The file depends on `test_sve_acle.h` and the common `check-function-bodies` DejaGnu footer used across this testsuite directory.

## Integration Points
This file sits between ACLE unsigned high-half multiply APIs and the backend SVE `umulh` selector. It makes sure typed and overloaded entry points converge on the same generated instruction patterns.

## Risks
The biggest semantic risk is accidental use of signed high-half multiply logic. Backend register-allocation changes are another risk because the test intentionally constrains tied and untied setup sequences.

## Test/Build Signals
The key signal is a clean `check-function-bodies` pass over 21 generated functions. Expected assembly includes `umulh`, `mov`, and `movprfx`.
