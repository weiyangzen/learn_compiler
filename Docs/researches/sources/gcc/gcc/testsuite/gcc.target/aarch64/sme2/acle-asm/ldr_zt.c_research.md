# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/ldr_zt.c

## Purpose

This file tests lowering of the SME2 shared-table load intrinsic `svldr_zt` into `ldr zt0` with a small set of address forms. It focuses on shared `zt0` access in streaming-compatible mode rather than on algorithmic behavior.

## Important APIs/Data Structures

Macro entry points: `PROTO`.

ACLE intrinsics used: `svldr_zt`, `svcntsb`.

Primary vector/scalar types referenced: `void`, `char`.

Representative generated test wrappers: `ldr_zt0_x0`, `ldr_zt0_x0p1`, `ldr_zt0_x0p64`, `ldr_zt0_x0_vl1`.

## Control Flow

The file contains 4 simple `PROTO` wrappers. Each function computes a single pointer expression, calls `svldr_zt`, and returns. The cases cover the raw base pointer, byte offsets of `+1` and `+64`, and a vector-length-based increment through `svcntsb()` that should become `addsvl` before the `ldr zt0`.

## Dependencies

Header dependency: `test_sme2_acle.h` provides the macro scaffolding and ACLE declarations consumed by this source.

Preprocessor flags in-file: `STREAMING_COMPATIBLE`, `SHARED_ZT0`.

## Integration Points

Integration points are the SME2 shared-ZT state model, the streaming-compatible calling environment implied by the local defines, and the testsuite regex harness that validates exact `ldr zt0` lowering.

## Risks

This coverage is narrow and intentionally brittle around addressing forms. Regressions in streaming-state handling, shared-`zt0` constraints, or address lowering could silently change the emitted instruction sequence even though the surface C code still compiles.

## Test/Build Signals

Assembly is validated against these mnemonics or helpers: `ldr`, `ret`, `add`, `addsvl`.

The file contributes 4 wrapper test case(s): `ldr_zt0_x0`, `ldr_zt0_x0p1`, `ldr_zt0_x0p64`, `ldr_zt0_x0_vl1`.
