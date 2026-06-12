# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_bf16_x2.c

## Purpose
This file is a GCC AArch64 ACLE codegen test for non-temporal SVE2.1 bfloat16 tuple loads. It checks that both the typed intrinsic `svldnt1_bf16_x2` and the overloaded `svldnt1_x2` lower to a 2-register `ldnt1h` load with the expected addressing forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the core harness macro and emits one function per assembly pattern check.
- The main value types are `svbfloat16x2_t` and `bfloat16_t`.
- The tested APIs are `svldnt1_bf16_x2`, `svldnt1_x2`, `svldnt1_vnum_bf16_x2`, and `svldnt1_vnum_x2`.
- The generated functions exercise tuple destinations in `z` registers and predicate-as-counter inputs such as `pn8`, `pn0`, `pn7`, and `pn15`.

## Control Flow
After the test directives, header include, and `+sve2p1` target pragma, the file is a flat list of macro-generated functions. The cases cover base and indexed loads, VL-scaled positive and negative displacements using `svcnth()`, alternate tuple destinations, predicate moves into legal `pn` registers, and `vnum` addressing including a runtime `x1` multiplier case.

## Dependencies
The file depends directly on `test_sve_acle.h` for the `TEST_LOAD_COUNT` macro and ACLE test scaffolding. It also depends on GCC recognizing `#pragma GCC target "+sve2p1"` and, when `STREAMING_COMPATIBLE` is defined, `+sme2`.

## Integration Points
The key integration point is the `check-function-bodies` DejaGnu hook, which matches each generated function body against `ldnt1h` regexes. This ties the ACLE front end, overload resolution, and AArch64 backend selection together in one compile-only test.

## Risks
The test is intentionally regex-heavy, so harmless backend reshaping can cause failures. The comments already allow some flexibility for register materialization, but changes in tuple register allocation, `addvl` formation for `-18`, or predicate remapping can still create brittle mismatches.

## Test/Build Signals
`dg-do assemble` runs when `aarch64_asm_sve2p1_ok` is available, with a compile-only fallback otherwise. The final signal is a non-ILP32 `check-function-bodies` pass that confirms the expected `ldnt1h` encodings for base, indexed, immediate, and `vnum` forms.
