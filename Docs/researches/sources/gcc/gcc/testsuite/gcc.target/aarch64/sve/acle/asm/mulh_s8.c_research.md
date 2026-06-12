# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_s8.c

## Purpose
This file validates signed byte-sized SVE high-half multiply. It checks that the backend emits `smulh` correctly for 8-bit lanes across all supported predicate forms.

## Important APIs/Data Structures
Important APIs are `svmulh_s8_m`, `svmulh_s8_z`, `svmulh_s8_x`, `svmulh_n_s8_m`, `svmulh_n_s8_z`, `svmulh_n_s8_x`, and overloaded `svmulh_m`, `svmulh_z`, `svmulh_x`. The harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. Key data structures are `svint8_t` and scalar `int8_t`.

## Control Flow
The file tests vector-vector, scalar-register, and immediate `11` operands under `_m`, `_z`, and `_x` modes. Tied and untied destination coverage ensures that `movprfx` behavior for narrow integer high-half multiply remains correct.

## Dependencies
It depends on `test_sve_acle.h` and the DejaGnu `check-function-bodies` rule for final validation.

## Integration Points
This test connects ACLE signed byte `svmulh` intrinsics to the SVE `smulh` instruction family. It also checks that the overloaded aliases match the typed intrinsic behavior exactly.

## Risks
Narrow signed high-half multiply is easy to regress because it is uncommon and shares backend machinery with wider forms. Predication and register-tie handling can also change independently of arithmetic correctness.

## Test/Build Signals
The pass signal is a successful `check-function-bodies` scan over 21 generated functions. The expected instruction set is centered on `smulh`, with `mov` and `movprfx` in setup paths.
