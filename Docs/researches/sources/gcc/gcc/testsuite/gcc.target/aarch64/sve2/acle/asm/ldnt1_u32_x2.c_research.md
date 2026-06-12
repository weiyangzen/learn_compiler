# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u32_x2.c

## Purpose
This file tests unsigned 32-bit 2-register non-temporal tuple loads. It checks that `svldnt1_u32_x2` and `svldnt1_x2` lower to the expected `ldnt1w` instruction forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` provides the per-function test harness.
- The important types are `svuint32x2_t` and `uint32_t`.
- The tested entry points are `svldnt1_u32_x2`, `svldnt1_x2`, `svldnt1_vnum_u32_x2`, and `svldnt1_vnum_x2`.
- The cases use tuple destinations, `pn` predicates, base addresses, and `svcntw()` displacement calculations.

## Control Flow
The file defines a flat list of macro-generated functions after feature setup. It covers base addressing, indexed addressing with `lsl #2`, constant positive and negative VL multiples, tuple destination variation, low-predicate remaps, and `vnum` forms for both constants and runtime `x1`.

## Dependencies
The direct dependency is `test_sve_acle.h`; the rest of the behavior is controlled by the target pragmas and DejaGnu directives. No runtime support is needed.

## Integration Points
The test validates the bridge between unsigned 32-bit ACLE tuple intrinsics and backend `ldnt1w` generation. The overloaded interface is checked against the typed form so both front-end paths are covered.

## Risks
Backend changes in offset materialization, predicate copying, or tuple placement can invalidate the regexes without changing semantics. The `m18` and `vnum_x1` cases are the most exposed.

## Test/Build Signals
It assembles on SVE2.1-capable targets and otherwise compiles only. The final non-ILP32 `check-function-bodies` pass is the decisive signal.
