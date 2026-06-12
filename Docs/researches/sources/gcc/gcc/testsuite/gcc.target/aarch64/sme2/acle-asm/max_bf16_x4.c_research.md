# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/max_bf16_x4.c

## Purpose

This file tests tuple-wise SME2 max intrinsics for `bf16` data in x4 groups. It checks that both the tuple-to-tuple and `single` broadcast-style forms lower to `bfmax` with the expected register grouping and operand ordering.

## Important APIs/Data Structures

Macro entry points: `TEST_XN`, `TEST_XN_SINGLE`, `TEST_XN_SINGLE_AWKWARD`, `TEST_XN_SINGLE_Z15`.

ACLE intrinsics used: `svmax_bf16_x4`, `svmax`, `svmax_single_bf16_x4`.

Primary vector/scalar types referenced: `svbfloat16x4_t`, `svbfloat16_t`.

Representative generated test wrappers: `max_z0_z0_z4`, `max_z0_z4_z0`, `max_z0_z4_z28`, `max_z18_z18_z4`, `max_z23_z23_z28`, `max_z28_z28_z0` ...

## Control Flow

The file expands into 17 wrappers across `TEST_XN, TEST_XN_SINGLE, TEST_XN_SINGLE_AWKWARD, TEST_XN_SINGLE_Z15`. The first group exercises tuple-vs-tuple max with different source/destination overlaps; the second group exercises `svmax_single_*` forms that mix a tuple operand with one scalar-vector source lane. Several cases intentionally force awkward register movement, including high tuples like `z24-z27` or `z28-z31`, preserved results for `z1`, and special source registers such as `z15` or `z16`.

## Dependencies

Header dependency: `test_sme2_acle.h` provides the macro scaffolding and ACLE declarations consumed by this source.

Per-file target tuning: `#pragma GCC target "+sve-b16b16"`.

DejaGNU directives constrain how the tests run: `dg-do assemble { target aarch64_asm_sve-b16b16_ok }`; `dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } }`.

## Integration Points

Integration points are the ACLE tuple max intrinsics, overload resolution to the generic `svmax` spelling used as an oracle in the macros, and backend register-allocation decisions that must still preserve the expected tuple grouping in assembly.

## Risks

These tests depend heavily on the allocator and move-insertion strategy. A backend change that still emits a semantically correct max can fail the regex if it reshuffles tuple registers differently, while a real bug in operand ordering, signedness, or bf16 feature gating would also surface here.

## Test/Build Signals

DejaGNU directives present: `dg-do assemble { target aarch64_asm_sve-b16b16_ok }`; `dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } }`.

Feature enablement is explicit via `+sve-b16b16`.

Assembly is validated against these mnemonics or helpers: `bfmax`, `ret`, `mov`.

The file contributes 17 wrapper test case(s): `max_z0_z0_z4`, `max_z0_z4_z0`, `max_z0_z4_z28`, `max_z18_z18_z4`, `max_z23_z23_z28`, `max_z28_z28_z0`, `max_z0_z0_z18`, `max_z4_z4_z23` ...
