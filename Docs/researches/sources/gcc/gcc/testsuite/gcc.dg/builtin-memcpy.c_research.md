# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-memcpy.c

## Purpose
Testsuite role: `compile`. It probes when memcpy calls remain explicit, warn for bounds issues, or survive optimization in the expected count.

## Important APIs/Data Structures
Defined functions: f1, f2, f4, f8, f16, f32. Harness directives present: dg-do, dg-options, dg-warning, dg-final.

## Control Flow
Defined functions: f1, f2, f4, f8, f16, f32. Control-flow keywords seen: for=1.

## Dependencies
Calls or references libc-style entry points such as memcpy. Harness dependencies: dg-options=-O2 -Wall -fdump-tree-optimized.

## Integration Points
It integrates with middle-end builtin folding by scanning GIMPLE, release-SSA, or optimized dumps for the presence or absence of assertion/folding artifacts.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: \\\[-Warray-bounds. Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O2 -Wall -fdump-tree-optimized. Final checks: scan-tree-dump-times "memcpy" 6 "optimized".
