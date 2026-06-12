# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_bf16_x4.c

## Purpose
This file validates 4-register non-temporal bfloat16 tuple loads for SVE2.1. It ensures that `svldnt1_bf16_x4` and `svldnt1_x4` produce a single `ldnt1h` tuple load over `z0-z3` or another valid 4-register group.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates the per-case functions and expected assembly checks.
- The tuple and element types are `svbfloat16x4_t` and `bfloat16_t`.
- The tested entry points are `svldnt1_bf16_x4`, `svldnt1_x4`, `svldnt1_vnum_bf16_x4`, and `svldnt1_vnum_x4`.
- The file stresses tuple register groups, predicate-as-counter operands, and a runtime `x1` `vnum` path.

## Control Flow
The file is a sequential catalog of macro expansions after the target setup. It checks base and indexed loads, small and large VL multiples through `svcnth()`, negative displacements down to `m36`, awkward destination groups such as `z17` and `z22`, and matching `vnum` cases for both constant and variable tuple numbers.

## Dependencies
It includes `test_sve_acle.h` and relies on GCC's DejaGnu directives plus `#pragma GCC target "+sve2p1"`. When `STREAMING_COMPATIBLE` is set, the optional `+sme2` pragma widens the accepted target feature set.

## Integration Points
The file integrates with the same `check-function-bodies` mechanism as the other tuple-load tests, but here the backend must also preserve a legal 4-register tuple grouping. The regexes intentionally allow some flexibility for materialized large offsets while still demanding `ldnt1h` as the load mnemonic.

## Risks
This file is more exposed to allocator and scheduling changes than the x2 variant because 4 consecutive destination registers are required. Large-offset fallbacks, tuple regrouping around `z17` or `z22`, and changes in `vnum` lowering are the main reasons it could fail without a true semantic regression.

## Test/Build Signals
The test assembles only on targets with `aarch64_asm_sve2p1_ok`, otherwise it compiles as a fallback. Success is the final `check-function-bodies` pass confirming the expected `ldnt1h` tuple-load shapes for every constant and variable case, excluding ILP32.
