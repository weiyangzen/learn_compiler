# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/nmla_f16.c

## Purpose
This file tests negative fused multiply-accumulate for 16-bit floating-point SVE vectors. It validates that `svnmla` intrinsics lower to `fnmla` or equivalent `fnmad` forms depending on operand layout.

## Important APIs/Data Structures
The main APIs are `svnmla_f16_m`, `svnmla_f16_z`, `svnmla_f16_x`, `svnmla_n_f16_m`, `svnmla_n_f16_z`, `svnmla_n_f16_x`, and overloaded `svnmla_m`, `svnmla_z`, `svnmla_x`. The harness uses `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD`. Important data structures are `svfloat16_t`, scalar `__fp16`, and `svptrue_b16`.

## Control Flow
The file spans vector-vector, scalar-register, and immediate `2` forms across `_m`, `_z`, and `_x` predicate modes. Tied1/tied2/tied3 cases model different aliasing patterns among destination and multiplicands. Several regexes allow `fnmad` instead of `fnmla` in zeroing and `_x` forms because operand permutation can produce an equivalent fused negative multiply-add/subtract instruction.

## Dependencies
This file depends on `test_sve_acle.h` for declarations and harness macros, and on DejaGnu `check-function-bodies` for assembly verification.

## Integration Points
The file integrates ACLE `svnmla` intrinsics with backend fused-operation instruction selection. It checks that typed and overloaded APIs, scalar-lane materialization, and predication all remain consistent even when different fused instructions are algebraically interchangeable.

## Risks
Fused negative multiply-accumulate is highly sensitive to operand order and destination ties, so backend canonicalization changes can swap `fnmla` and `fnmad`. The regex alternatives absorb some of that, but this file will still be noisy if GCC changes its preferred normal form.

## Test/Build Signals
The main signal is `check-function-bodies` success over 35 generated tests. Expected assembly includes `fnmla`, `fnmad`, `movprfx`, `fmov`, and `ptrue`.
