# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/stack_clash_3.c

## Purpose
This compile-only file is a smaller shrink-wrap regression for stack-clash-protected SVE frames inside conditional blocks. It checks that GCC can place the VL-based save area before a branch, but only spill the callee-saved predicates that become live inside the taken path.

## Important APIs/Data Structures
The important APIs are `svptrue_b8` and the two functions `test_1` and `test_2`. The main data structure is the one-VL save area used for predicate preservation plus a small GPR save for `x24`.

## Control Flow
Both functions first force `x24` live, create a VL-dependent save region, then branch on `n`. Only the taken branch introduces local state and predicate clobbers; afterwards the function synthesizes `svptrue_b8()`, tears down the frame, and returns. `test_2` simply widens the live predicate set from one register to three.

## Dependencies
Dependencies are `#pragma GCC aarch64 "arm_sve.h"`, shrink-wrap, stack-clash protection, and DejaGNU body checks. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O -fshrink-wrap -fstack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

## Integration Points
This file integrates branch-sensitive liveness with the SVE save expander. It complements the larger stack-clash families by proving that conditional predicate spills are still anchored to the right VL-sized save area.

## Risks
The test is vulnerable to changes in where GCC chooses to place the branch or how aggressively it shrink-wraps the GPR save. Even if semantics are unchanged, a different placement of the `cbz` or the predicate stores can break the regex.

## Test/Build Signals
Test signals are compile-only function-body scans under `-fshrink-wrap -fstack-clash-protection -g`. The comments assert a conditional spill shape followed by `ptrue` and a one-VL unwind sequence. File directives: { dg-do compile }; { dg-options "-O -fshrink-wrap -fstack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

