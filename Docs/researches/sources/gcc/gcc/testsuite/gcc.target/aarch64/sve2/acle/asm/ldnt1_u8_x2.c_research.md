# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u8_x2.c

## Purpose
This file tests unsigned 8-bit 2-register non-temporal tuple loads. It verifies that `svldnt1_u8_x2` and `svldnt1_x2` lower to `ldnt1b` across the expected addressing and tuple-number cases.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` provides the macro-based function generator.
- The important types are `svuint8x2_t` and `uint8_t`.
- The tested APIs are `svldnt1_u8_x2`, `svldnt1_x2`, `svldnt1_vnum_u8_x2`, and `svldnt1_vnum_x2`.
- The file uses tuple destinations, `pn` predicates, base pointers, and `svcntb()` displacement calculations.

## Control Flow
The file is a flat suite of macro-generated functions after the target setup block. It covers direct loads, byte-indexed loads, positive and negative VL multiples, destination tuple variation, predicate remapping, and both constant and runtime `vnum` addressing.

## Dependencies
It depends directly on `test_sve_acle.h` and on the DejaGnu target directives that establish the SVE2.1 compilation mode. There is no runtime dependency.

## Integration Points
This test ensures that unsigned 8-bit tuple-load intrinsics integrate with backend `ldnt1b` selection and with the generic overloaded `svldnt1_x2` interface. The body regexes are the point where front-end and backend behavior meet.

## Risks
The main fragility is regex sensitivity to backend address normalization and tuple placement. The `m18` case and the variable `vnum_x1` form are the most likely to reflect such changes.

## Test/Build Signals
The file assembles on SVE2.1-capable targets and otherwise falls back to compile-only checking. The final non-ILP32 `check-function-bodies` pass is the authoritative result.
