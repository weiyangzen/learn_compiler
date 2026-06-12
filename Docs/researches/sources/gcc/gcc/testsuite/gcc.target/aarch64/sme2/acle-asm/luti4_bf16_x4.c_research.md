# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/luti4_bf16_x4.c

## Purpose

This file is a GCC AArch64 SME2 ACLE code-generation test for `luti4` lane lookups from `zt0`. It verifies the x4 tuple intrinsic form for `bf16` data and checks that the compiler preserves the immediate lane selection in the resulting `luti4` instruction.

## Important APIs/Data Structures

Macro entry points: `TEST_XN_SINGLE`.

ACLE intrinsics used: `svluti4_lane_zt_bf16_x4`.

Primary vector/scalar types referenced: `svbfloat16x4_t`, `svuint8_t`.

Representative generated test wrappers: `luti4_z1_z0_0`, `luti4_z18_z5_1`, `luti4_z24_z7_0`, `luti4_z28_z16_1`, `luti4_z24_z23_0`.

## Control Flow

The file expands into 5 `TEST_XN_SINGLE` wrappers. Each wrapper performs exactly one `svluti4_lane_zt_bf16_x4` call and returns. The variants change destination tuple placement and the lane immediate drawn from the source index vector, which stresses both instruction selection and register allocation when the destination tuple lives in low, middle, or high `z` registers.

## Dependencies

Header dependency: `test_sme2_acle.h` provides the macro scaffolding and ACLE declarations consumed by this source.

## Integration Points

Integration points are the ACLE lane-lookup intrinsics, the SME2 tuple register model around `zt0`, and the testsuite regex comments that encode the expected instruction mnemonic and lane literal.

## Risks

The main failure modes are incorrect lane-immediate encoding, mishandling of tuple-sized destinations, or extra move sequences that violate the regex intent. Because the file checks exact codegen shapes, harmless allocator differences can still require regex updates if the accepted alternatives are too narrow.

## Test/Build Signals

Assembly is validated against these mnemonics or helpers: `luti4`, `mov`, `ret`.

The file contributes 5 wrapper test case(s): `luti4_z1_z0_0`, `luti4_z18_z5_1`, `luti4_z24_z7_0`, `luti4_z28_z16_1`, `luti4_z24_z23_0`.
