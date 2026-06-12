# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/stack_clash_1_1024.c

## Purpose
This file is the fixed-width `1024`-bit VLS variant of `stack_clash_1.c`. It verifies the same SVE callee-save and stack-clash-protection behavior as the scalable baseline, but with concrete byte-count stack frames and concrete `ptrue` widths so the backend cannot hide mistakes behind scalable arithmetic.

## Important APIs/Data Structures
The important APIs are the same seven `test_*` entry points, `svptrue_b8`, `svdup_s8`, and inline asm clobber lists for callee-saved `z` and `p` registers. The central data structure is the now-fixed-size stack frame that stores the SVE save area.

## Control Flow
Control flow remains linear in each function: create a frame of about 2304 bytes for the heaviest case, spill selected callee-saved registers, form the return value, reload, and return. Compared with the scalable base, this file’s comments lock the exact `ptrue` width and immediate frame sizes expected for a 1024-bit vector length.

## Dependencies
Dependencies are `#pragma GCC aarch64 "arm_sve.h"`, VLS code generation under `-msve-vector-bits=1024`, stack-clash-protected prologues, and body matching through DejaGNU. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O -mlittle-endian -fshrink-wrap -fstack-clash-protection -msve-vector-bits=1024 -g" }; { dg-final { check-function-bodies "**" "" } }

## Integration Points
The file integrates the same backend subsystems as `stack_clash_1.c` but makes them easier to diagnose by forcing deterministic frame sizes. It complements the scalable test by checking concrete code paths such as paired `q` spills in the 128-bit case and larger immediate frames at wider widths.

## Risks
The test is brittle with respect to prologue reshaping and save-form selection. Width-specific lowering choices such as using `q` register pairs at 128 bits can make one variant fail while the scalable baseline still passes.

## Test/Build Signals
Test and build signals are compile-only `check-function-bodies` scans with `-msve-vector-bits=1024` and expected fixed-width predicates such as `ptrue p0.b using vl128`. File directives: { dg-do compile }; { dg-options "-O -mlittle-endian -fshrink-wrap -fstack-clash-protection -msve-vector-bits=1024 -g" }; { dg-final { check-function-bodies "**" "" } }

