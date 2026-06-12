# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_f16_x4.c

## Purpose
This file checks 4-register float16 non-temporal tuple loads for the AArch64 SVE2.1 ACLE surface. Its job is to prove that `svldnt1_f16_x4` and `svldnt1_x4` are emitted as `ldnt1h` tuple loads across the full constant-offset and `vnum` space covered by the test.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates each test function and the associated regex expectation.
- The important tuple type is `svfloat16x4_t`, paired with `float16_t`.
- Tested APIs are `svldnt1_f16_x4`, `svldnt1_x4`, `svldnt1_vnum_f16_x4`, and `svldnt1_vnum_x4`.
- The file exercises 4-register tuple groups, predicate operands, and runtime or constant `vnum` selectors.

## Control Flow
After target setup, the body is a linear series of function definitions driven by macros. It covers base and indexed addressing, positive displacements up to `32 * svcnth()`, negative displacements down to `-36 * svcnth()`, nontrivial tuple destination groups, predicate remapping from `pn0` and `pn7`, and the variable-index `vnum_x1` path.

## Dependencies
This test depends on `test_sve_acle.h`, GCC SVE ACLE support, and the DejaGnu body checker. It is also feature-gated by `+sve2p1` and optionally `+sme2`.

## Integration Points
Its integration surface is the same GCC ACLE-to-backend pipeline as the other tuple tests, but the x4 variant places extra pressure on tuple register grouping. `check-function-bodies` is the final verifier that front-end intrinsic spelling and backend tuple encoding stay aligned.

## Risks
Four-register tuple loads are more likely than x2 loads to be disturbed by register allocation or by alternative legalization for large offsets. Cases such as `z17`, `z22`, `m36`, and the runtime `vnum` multiply path are the most sensitive spots.

## Test/Build Signals
The file uses assemble-vs-compile target gating and ends with `check-function-bodies` for non-ILP32 targets. Passing means every generated case still maps to the expected `ldnt1h` tuple-load pattern.
