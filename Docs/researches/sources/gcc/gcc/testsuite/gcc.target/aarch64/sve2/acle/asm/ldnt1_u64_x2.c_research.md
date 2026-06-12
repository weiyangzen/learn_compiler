# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u64_x2.c

## Purpose
This file tests unsigned 64-bit 2-register non-temporal tuple loads. It verifies that `svldnt1_u64_x2` and `svldnt1_x2` lower to `ldnt1d` across the expected base, indexed, displacement, and `vnum` forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the harness macro that emits each function and regex check.
- The main types are `svuint64x2_t` and `uint64_t`.
- The tested APIs are `svldnt1_u64_x2`, `svldnt1_x2`, `svldnt1_vnum_u64_x2`, and `svldnt1_vnum_x2`.
- The file uses tuple destinations, `pn` predicates, base pointers, and `svcntd()` VL counts.

## Control Flow
After the target directives and include, the file becomes a sequential list of macro-generated tests. It covers base addressing, `x0 + x1` scaled by `lsl #3`, positive and negative VL displacements, destination tuple variation, predicate remapping, and matching constant and runtime `vnum` cases.

## Dependencies
The direct code dependency is `test_sve_acle.h`; the rest of the test environment is supplied by GCC target pragmas and DejaGnu body checking. No execution support is required.

## Integration Points
This file validates the integration between unsigned 64-bit ACLE tuple-load APIs and backend `ldnt1d` selection. It also checks that the overloaded interface stays aligned with the typed unsigned 64-bit variant.

## Risks
Most risk comes from assembly-pattern brittleness rather than incorrect semantics. The `addvl` handling for `m18`, low-predicate remaps, and the variable `vnum_x1` case are the most likely to surface backend reshaping.

## Test/Build Signals
The file assembles on `aarch64_asm_sve2p1_ok` targets and otherwise falls back to compile-only mode. The final non-ILP32 `check-function-bodies` pass must find all expected `ldnt1d` patterns.
