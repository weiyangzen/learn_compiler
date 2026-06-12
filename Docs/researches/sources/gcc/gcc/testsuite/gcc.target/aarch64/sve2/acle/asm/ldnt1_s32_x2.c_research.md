# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s32_x2.c

## Purpose
This file validates signed 32-bit 2-register non-temporal tuple loads. It checks that `svldnt1_s32_x2` and `svldnt1_x2` lower to `ldnt1w` across direct, indexed, displacement, and `vnum` addressing modes.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` builds every test function and corresponding regex expectation.
- The key types are `svint32x2_t` and `int32_t`.
- The tested entry points are `svldnt1_s32_x2`, `svldnt1_x2`, `svldnt1_vnum_s32_x2`, and `svldnt1_vnum_x2`.
- The file uses tuple destinations, `pn` predicates, base pointers, and `svcntw()`-scaled offsets.

## Control Flow
The source is a flat suite of macro-instantiated functions after target setup. It covers base loads, indexed loads with `lsl #2`, positive and negative VL multiples including an `addvl` path for `-18`, alternate destination tuples, predicate remaps from `pn0` and `pn7`, and both constant and runtime `vnum` cases.

## Dependencies
It depends directly on `test_sve_acle.h` and on the DejaGnu directives at the top of the file. The SVE2.1 feature environment is established through `#pragma GCC target "+sve2p1"` and optional `+sme2`.

## Integration Points
This test connects the signed 32-bit ACLE tuple-load surface to the backend `ldnt1w` instruction selector. The overloaded intrinsic form is checked in parallel with the typed form, so the file also guards overload resolution.

## Risks
Regex-based assembly tests are vulnerable to backend reshaping without semantic regression. The `m18` `addvl` case, low-predicate remaps, and runtime `vnum_x1` addressing are the most sensitive patterns.

## Test/Build Signals
The file assembles when `aarch64_asm_sve2p1_ok` is true and otherwise compiles as a fallback. The authoritative signal is the final non-ILP32 `check-function-bodies` pass for all expected `ldnt1w` forms.
