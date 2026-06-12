# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_s16.c

## Purpose
This file tests signed high-half multiply for 16-bit SVE integers. It verifies that ACLE `svmulh` intrinsics lower to `smulh` with the correct predicate and register-tie behavior.

## Important APIs/Data Structures
Key APIs are `svmulh_s16_m`, `svmulh_s16_z`, `svmulh_s16_x`, `svmulh_n_s16_m`, `svmulh_n_s16_z`, `svmulh_n_s16_x`, and overloaded `svmulh_m`, `svmulh_z`, `svmulh_x`. Harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. Important data structures are `svint16_t`, scalar `int16_t`, predicates, and vector registers.

## Control Flow
The file covers `_m`, `_z`, and `_x` forms for vector-vector, scalar-register, and immediate `11` multiplication. Tied and untied variants force different `movprfx` patterns, while `_z` cases verify zeroing setup and `_x` cases verify merge semantics without extra zeroing.

## Dependencies
The file includes `test_sve_acle.h` and relies on the standard DejaGnu `check-function-bodies` footer. No local constants are defined beyond what the test macros and intrinsic declarations supply.

## Integration Points
This file links ACLE `svmulh` spelling to the signed SVE `smulh` instruction family. It checks equivalence between typed and overloaded intrinsic forms across all supported predicate modes.

## Risks
High-half multiply is a niche operation, so backend regressions can go unnoticed without a dedicated test like this. Register-tie handling is also fragile because small allocation changes can alter whether `movprfx` is required.

## Test/Build Signals
The main signal is `check-function-bodies` over 21 generated functions. Expected assembly markers are `smulh`, `mov`, and `movprfx`.
