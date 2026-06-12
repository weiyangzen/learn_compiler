# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s16_x4.c

## Purpose
This file validates the signed 16-bit 4-register tuple form of `ldnt1`. It checks that `svldnt1_s16_x4` and the overloaded `svldnt1_x4` are emitted as `ldnt1h` tuple loads with valid grouping and addressing.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates every test function and expected regex.
- The tuple and element types are `svint16x4_t` and `int16_t`.
- The tested APIs are `svldnt1_s16_x4`, `svldnt1_x4`, `svldnt1_vnum_s16_x4`, and `svldnt1_vnum_x4`.
- The file stresses 4-register tuple grouping, `svcnth()` scaling, predicates, and variable `vnum` computation.

## Control Flow
The body is a linear matrix of macro-generated functions after feature setup. It covers base and indexed loads, positive displacements up to `32 * svcnth()`, negative displacements down to `-36 * svcnth()`, nontrivial destination groups, predicate remaps from low-numbered inputs, and both constant and runtime tuple-number forms.

## Dependencies
It depends on `test_sve_acle.h`, DejaGnu body checking, and the `+sve2p1` target configuration, with optional `+sme2` for streaming-compatible builds. No other source file is referenced directly.

## Integration Points
The file integrates signed 16-bit tuple-load intrinsics with the generic GCC assembly test harness. Its output checks simultaneously validate overload selection, backend instruction choice, and legal 4-register tuple allocation.

## Risks
The x4 variant is sensitive to register allocator decisions and to alternate lowering for large tuple-number offsets. Cases such as `m36`, `z17`, `z22`, and `vnum_x1` are the highest-risk points for code-shape churn.

## Test/Build Signals
The directives select assembly when `aarch64_asm_sve2p1_ok` is available and compile-only fallback otherwise. A non-ILP32 `check-function-bodies` pass over all expected `ldnt1h` cases is the success signal.
