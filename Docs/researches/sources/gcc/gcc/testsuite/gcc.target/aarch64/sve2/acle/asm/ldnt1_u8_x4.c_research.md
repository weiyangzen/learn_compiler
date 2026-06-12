# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u8_x4.c

## Purpose
This file validates unsigned 8-bit 4-register non-temporal tuple loads. It checks that `svldnt1_u8_x4` and `svldnt1_x4` lower to a legal `ldnt1b` tuple-load sequence over four destination registers.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the reusable function-generation and regex-check macro.
- The principal types are `svuint8x4_t` and `uint8_t`.
- The tested APIs are `svldnt1_u8_x4`, `svldnt1_x4`, `svldnt1_vnum_u8_x4`, and `svldnt1_vnum_x4`.
- The file stresses tuple grouping, `svcntb()`-scaled offsets, predicates, and runtime `vnum` arithmetic.

## Control Flow
After the feature setup, the file enumerates base, indexed, displacement, destination-group, predicate-remap, and `vnum` cases. The x4 coverage includes large positive and negative tuple numbers and the runtime `x1` form.

## Dependencies
Its direct dependency is `test_sve_acle.h`, with GCC target pragmas and DejaGnu body matching supplying the rest of the environment. There are no external runtime hooks.

## Integration Points
This file validates both ACLE lowering and backend 4-register tuple allocation for the unsigned byte family. The overloaded and typed entry points are checked together to keep their backend contract synchronized.

## Risks
The x4 file is vulnerable to backend regrouping and offset-lowering changes that preserve semantics but alter code shape. Cases around `z17`, `z22`, `m36`, and `vnum_x1` are the main risk points.

## Test/Build Signals
The file assembles only when `aarch64_asm_sve2p1_ok` is available and otherwise compiles as fallback. A passing non-ILP32 `check-function-bodies` run over all expected `ldnt1b` tuple-load patterns is the success signal.
