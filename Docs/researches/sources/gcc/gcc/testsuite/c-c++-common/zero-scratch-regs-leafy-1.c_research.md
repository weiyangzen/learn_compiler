# Research: sources/gcc/gcc/testsuite/c-c++-common/zero-scratch-regs-leafy-1.c

## Purpose
This file contributes GCC testsuite coverage for zero-call-used-regs attribute and backend code-generation contracts. It belongs to the `zero-scratch-regs-leafy` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: __attribute__, main.
- Attributes or standard attributes exercised: noipa.

## Control flow
Execution starts from __attribute__, main when the harness compiles, runs, or imports this file. Visible control constructs include 2 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: run. Primary harness options: -O2 -fzero-call-used-regs=leafy. The test contract is encoded inline in `zero-scratch-regs-leafy-1.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Backend-specific register-zeroing behavior varies by target and leaf/non-leaf analysis, so target gating and codegen drift are the main regression risks. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 15 source lines, 1 dg-do markers, 1 dg-options markers, 2 function bodies.
