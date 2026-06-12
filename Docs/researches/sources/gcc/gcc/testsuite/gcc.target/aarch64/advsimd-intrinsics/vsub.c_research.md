# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vsub.c

## Purpose
This file validates `vsub`/`vsubq` over integer and unsigned vector forms, then adds explicit floating-point coverage that the generic binary-op harness does not provide by default. It is both a data file for the shared template and a local extension for FP32 and optional FP16 cases.

## Important APIs/Data Structures
Important APIs are `INSN_NAME vsub`, `TEST_MSG`, the large `expected` tables, `exec_vsub_f32`, and the `binary_op.inc` harness included at the midpoint. The float-specific path uses `VDUP`, `TEST_BINARY_OP`, and `CHECK_FP` macros from the local test framework. Headers/templates referenced: `"binary_op.inc"`. Locally visible functions: `exec_vsub_f32`. Key macros: `INSN_NAME`; `TEST_MSG`; `EXTRA_TESTS`.

## Control Flow
The included `binary_op.inc` drives the generic integer/unsigned execution. `exec_vsub_f32` then builds float vectors, duplicates constants into them, invokes the same binary-op macro for FP32 and optional FP16, and checks the results against separate floating-point reference arrays.

## Dependencies
Dependencies are the shared AdvSIMD harness macros brought in through `binary_op.inc` plus the implicit declarations available from this directory's headers. This source itself does not include `<arm_neon.h>`, relying on the shared harness path to provide the right context. Local integration files named by this source: `binary_op.inc`.

## Integration Points
It integrates by setting the macro contract expected by `binary_op.inc` and by supplying an `EXTRA_TESTS` hook that extends the shared harness for floating-point coverage. That pattern is common in this directory when a template handles most but not all operand families.

## Risks
The file depends on non-local template behavior, so macro-renaming or hook-order changes can silently break coverage. The float references are also hand-coded hexadecimal payloads, which makes them brittle to representation or rounding-expectation changes.

## Test/Build Signals
The file has little or no local DejaGnu metadata; its role is mainly as a helper/include body consumed by other tests.
