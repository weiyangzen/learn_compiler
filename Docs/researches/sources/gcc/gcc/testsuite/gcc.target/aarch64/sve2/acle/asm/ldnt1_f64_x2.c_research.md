# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_f64_x2.c

## Purpose
This file tests 2-register float64 non-temporal tuple loads in GCC's SVE2.1 ACLE implementation. It verifies that both typed and overloaded entry points lower to `ldnt1d` with the expected 64-bit address scaling and `vnum` handling.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` provides the test-function scaffold.
- The main types are `svfloat64x2_t` and `float64_t`.
- The intrinsics under test are `svldnt1_f64_x2`, `svldnt1_x2`, `svldnt1_vnum_f64_x2`, and `svldnt1_vnum_x2`.
- Address expressions rely on base pointers, `svcntd()` counts, tuple destinations, and `pn` predicates.

## Control Flow
The file expands a fixed sequence of cases after target setup. Those cases cover base addressing, `x0 + x1` with `lsl #3`, positive and negative VL multiples including `m18` through `addvl`, tuple destination variation, explicit predicate remaps, and both constant and variable `vnum` forms.

## Dependencies
The test relies on `test_sve_acle.h` for macro definitions and ACLE declarations, and on GCC target pragmas for `+sve2p1` and optional `+sme2`. The verification path depends entirely on DejaGnu body matching.

## Integration Points
Its integration role is to verify that the ACLE front end and AArch64 backend agree on the doubleword non-temporal tuple-load instruction `ldnt1d`. This also checks that overloaded forms do not drift away from the typed float64 intrinsic.

## Risks
The main failure risks are backend normalization differences in offset materialization and tuple placement. Cases that expect `addvl`, predicate copies, or variable `vnum` math are the most likely to surface harmless code-shape changes.

## Test/Build Signals
The file assembles on `aarch64_asm_sve2p1_ok` targets and otherwise compiles without assembly execution. The final `check-function-bodies` directive for non-ILP32 targets is the decisive pass/fail signal.
