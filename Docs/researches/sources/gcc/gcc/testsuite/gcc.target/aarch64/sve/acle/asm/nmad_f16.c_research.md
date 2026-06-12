# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/nmad_f16.c

## Purpose
This file tests negative fused multiply-add for 16-bit floating-point SVE vectors. It validates that `svnmad` intrinsics lower to either `fnmad` or equivalent `fnmla` forms depending on operand ties and predicate mode.

## Important APIs/Data Structures
Key APIs are `svnmad_f16_m`, `svnmad_f16_z`, `svnmad_f16_x`, `svnmad_n_f16_m`, `svnmad_n_f16_z`, `svnmad_n_f16_x`, and overloaded `svnmad_m`, `svnmad_z`, `svnmad_x`. The harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD`. Important data structures are `svfloat16_t`, scalar `__fp16`, and `svptrue_b16`.

## Control Flow
The file builds `_m`, `_z`, and `_x` matrices over vector-vector, scalar-register, and immediate `2` forms. It has tied1/tied2/tied3 cases because any of the three arithmetic operands can influence the preferred encoding. Several zeroing and `_x` cases explicitly allow either `fnmad` or algebraically equivalent `fnmla` when the destination tie changes the most convenient instruction shape.

## Dependencies
The source depends on `test_sve_acle.h` and the DejaGnu `check-function-bodies` verification directive. There are no extra compile options.

## Integration Points
This file integrates ACLE fused negative multiply-add intrinsics with the backend’s selection between `fnmad` and equivalent `fnmla` forms. It also checks that typed and overloaded spellings behave identically under predication and scalar-lane materialization.

## Risks
Fused operations are highly sensitive to operand ordering, destination ties, and algebraic rewrites. A backend change can preserve mathematical meaning while switching between `fnmad` and `fnmla`, so the regex alternatives are necessary but still may need maintenance as canonical forms evolve.

## Test/Build Signals
The primary signal is `check-function-bodies` success over 35 generated functions. Expected assembly includes `fnmad`, `fnmla`, `movprfx`, `fmov`, and `ptrue`.
