# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_mf8_x4.c

## Purpose
This source checks 4-register mfloat8 non-temporal tuple loads for GCC's SVE2.1 ACLE support. It ensures that `svldnt1_mf8_x4` and `svldnt1_x4` lower to `ldnt1b` with valid 4-register grouping and expected offset handling.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` emits all test functions and regex checks.
- The important data types are `svmfloat8x4_t` and `mfloat8_t`.
- The tested APIs are `svldnt1_mf8_x4`, `svldnt1_x4`, `svldnt1_vnum_mf8_x4`, and `svldnt1_vnum_x4`.
- The file covers tuple groups, `svcntb()`-based offsets, predicate remapping, and runtime tuple-number selection.

## Control Flow
The file is a straight-line suite of macro-generated functions once target setup is complete. It checks indexed byte addressing, positive offsets through `32 * svcntb()`, negative offsets through `-36 * svcntb()`, edge tuple destinations, and matching constant and variable `vnum` forms.

## Dependencies
It depends on `test_sve_acle.h`, the SVE2.1 target-feature pragmas, and DejaGnu's `check-function-bodies` validator. No execution harness is needed because the test only inspects assembly output.

## Integration Points
The key integration point is that mfloat8 uses the same generic tuple-load framework as the other data families while still demanding the byte-form mnemonic `ldnt1b`. The x4 grouping also exercises backend register allocation constraints that are not visible in the intrinsic signatures.

## Risks
The x4 form is sensitive to backend regrouping, materialized large offsets, and alternative runtime `vnum` codegen. Cases that use `z17`, `z22`, or large positive and negative tuple numbers are the most likely to break if the backend changes shape.

## Test/Build Signals
Assembly is required on `aarch64_asm_sve2p1_ok` targets, with compile-only fallback otherwise. The final non-ILP32 body check must still match the expected `ldnt1b` tuple-load regexes for every case.
