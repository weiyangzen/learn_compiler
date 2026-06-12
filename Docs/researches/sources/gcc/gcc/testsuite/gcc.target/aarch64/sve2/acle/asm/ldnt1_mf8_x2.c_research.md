# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_mf8_x2.c

## Purpose
This file tests 2-register non-temporal mfloat8 tuple loads. It verifies that `svldnt1_mf8_x2` and the overloaded `svldnt1_x2` select the byte-sized `ldnt1b` tuple-load instruction with the correct direct, indexed, and `vnum` address forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the reusable test macro that emits one function per expected pattern.
- The primary types are `svmfloat8x2_t` and `mfloat8_t`.
- The intrinsics under test are `svldnt1_mf8_x2`, `svldnt1_x2`, `svldnt1_vnum_mf8_x2`, and `svldnt1_vnum_x2`.
- The file exercises tuple destinations, `pn` predicates, base pointers, and `svcntb()` scaling.

## Control Flow
After the target-feature boilerplate, the file is a flat test matrix. It covers base loads, byte-indexed loads with `x0 + x1`, positive and negative VL displacements, alternate tuple register groups, predicate remapping, and `vnum` variants including the runtime `x1` multiplier case.

## Dependencies
The direct source dependency is `test_sve_acle.h`, which must supply the harness macro and declarations for the ACLE forms used here. Feature gating is handled by `#pragma GCC target "+sve2p1"` and optionally `+sme2`.

## Integration Points
This file validates that the ACLE surface for mfloat8 plugs into the same tuple-load backend machinery as the integer and floating-point families, but with `ldnt1b` as the expected mnemonic. The body checks are the integration seam between high-level intrinsic spelling and emitted assembly.

## Risks
Because the test is pattern-based, backend changes in offset synthesis or tuple register placement can cause false positives. The variable `vnum_x1` case and the `m18` `addvl` case are the best indicators of such code-shape churn.

## Test/Build Signals
The file assembles when SVE2.1 assembly support is present and otherwise falls back to compile-only mode. Passing requires a non-ILP32 `check-function-bodies` match for every expected `ldnt1b` tuple-load case.
