# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/stack_clash_1.c

## Purpose
This is the scalable-vector baseline for the first stack-clash-protection family under `pcs/`. It checks that GCC can allocate and probe VL-scaled SVE save areas, preserve the right predicate and vector registers, and still return simple SVE values after large shrink-wrapped frames.

## Important APIs/Data Structures
Important APIs are `svptrue_b8`, `svdup_s8`, and seven test entry points that differ only in the clobbered callee-saved SVE registers. The important data structure is the implicit stack frame whose size is computed with `rdvl` or `cntb` and whose contents mirror the AArch64 SVE callee-save set.

## Control Flow
Each test is straight-line. An empty inline asm marks selected `z` or `p` registers live, GCC emits a VL-scaled frame allocation, spills the live callee-saved registers, synthesizes a simple SVE result such as `svptrue_b8()` or `svdup_s8(1)`, then reloads and returns. `test_2` is the trivial no-spill control case.

## Dependencies
Dependencies are `#pragma GCC aarch64 "arm_sve.h"`, AArch64 SVE save/restore lowering, `-fstack-clash-protection`, and DejaGNU `check-function-bodies`. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O -mlittle-endian -fshrink-wrap -fstack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

## Integration Points
This file integrates register allocation, shrink-wrap, stack-clash probing, and the SVE PCS save rules. The later fixed-width `stack_clash_1_*` variants reuse the same conceptual checks but lock the vector length so frame sizes become concrete byte counts.

## Risks
Because the oracles match whole assembly shapes, backend adjustments to probing strategy, save ordering, or register choice can invalidate the test. The scalable baseline is also inherently sensitive to how GCC expresses VL-scaled arithmetic such as `rdvl` versus `cntb`.

## Test/Build Signals
Test signals are compile-only regex body checks under `-O -mlittle-endian -fshrink-wrap -fstack-clash-protection -g`. The file’s comments expect VL-scaled allocation patterns like `18` and `ptrue p0.b using all`. File directives: { dg-do compile }; { dg-options "-O -mlittle-endian -fshrink-wrap -fstack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

