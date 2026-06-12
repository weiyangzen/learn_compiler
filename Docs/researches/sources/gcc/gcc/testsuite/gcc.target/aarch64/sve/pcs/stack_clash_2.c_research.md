# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/stack_clash_2.c

## Purpose
This is the scalable baseline for the second stack-clash family, focused on frames that mix SVE saves with ordinary GPR saves, stack arguments, and `alloca`. It checks that GCC composes those concerns correctly when shrink-wrap and stack-clash protection are both active.

## Important APIs/Data Structures
Important APIs are `take_stack_args`, `svptrue_b8`, `svptrue_b16`, `svdup_s32`, `__builtin_alloca`, and eleven `test_*` entry points. The important data structures are mixed frames that contain predicate save slots, optional GPR save slots for `x24`-`x26` and `x29`/`x30`, outgoing stack-argument space, and in some cases a secondary dynamic allocation.

## Control Flow
The file deliberately covers multiple control-flow patterns. Early tests use simple local variables or local SVE temporaries, middle tests add outgoing stack arguments and frame pointers, and the final tests combine large local arrays with `alloca(n)` so GCC must restore the original VL-based save area even when the current `sp` has moved again.

## Dependencies
Dependencies are `#pragma GCC aarch64 "arm_sve.h"`, the external `take_stack_args` declaration, AArch64 stack-clash probing, shrink-wrap, and DejaGNU body matching. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O -fshrink-wrap -fstack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

## Integration Points
This file integrates nearly every moving part of AArch64 function-frame construction for SVE-aware code: GPR preservation, predicate preservation, dynamic VL scaling, outgoing arguments, and nested dynamic stack growth. The fixed-width `stack_clash_2_*` files reuse the scenarios with deterministic byte counts.

## Risks
The tests can fail from either genuine ABI bugs or benign frame-layout refactors. `alloca`-based cases are especially delicate because any change in how GCC recovers the original save area pointer changes the expected assembly shape.

## Test/Build Signals
Test and build signals are compile-only regex checks under `-fshrink-wrap -fstack-clash-protection -g`. The comments encode expected VL arithmetic such as `4128` and specific restore sequences from both current `sp` and saved frame pointers. File directives: { dg-do compile }; { dg-options "-O -fshrink-wrap -fstack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

