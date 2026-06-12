# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-12.c

## Purpose
Register-to-register move regression for floating-point RVV types. It checks that pinned `vfloat32*` and `vfloat64*` assignments are lowered to the correct `vmv?r.v` copies under optimization.

## Important APIs and Data Structures
The file uses `vfloat32mf2_t` through `vfloat32m8_t` and `vfloat64m1_t` through `vfloat64m8_t` from `riscv_vector.h`, with explicit register bindings like `asm("v1")`, `asm("v4")`, and `asm("v16")`. Inline asm anchors keep both source and destination vector registers live, and `check-function-bodies` define the expected body shapes.

## Control Flow
Each function is a straight-line pinned-register copy. The first half covers 32-bit float vector registers, while the second half uses 64-bit floating-point vector modes stored through raw 64-bit pointer parameters so the test can treat them as opaque register payloads.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2`, the RVV float typedefs in `riscv_vector.h`, inline-asm register constraints, and the DejaGNU body checker.

## Integration Points
This file integrates with the RVV backend path that handles register copies for floating-point vector modes. It complements the integer `mov-10.c` and `mov-11.c` tests with FP payloads and whole-register groups.

## Risks
Register coalescing, scheduler movement, or changed handling of FP RVV modes could alter the required `vmv?r.v` sequence. The file is also sensitive to the convention of treating the 64-bit payload pointers as raw storage rather than typed `double *` interfaces.

## Test/Build Signals
Success is compile-only: every wrapper must match the expected `vmv?r.v` pattern under `check-function-bodies`.
