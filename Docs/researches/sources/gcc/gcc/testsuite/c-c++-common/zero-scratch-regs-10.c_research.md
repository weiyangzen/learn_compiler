# Research: sources/gcc/gcc/testsuite/c-c++-common/zero-scratch-regs-10.c

## Purpose
This file contributes GCC testsuite coverage for zero-call-used-regs attribute and backend code-generation contracts. It belongs to the `zero-scratch-regs` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: __attribute__, main.
- Declared routine surface: return, assert.
- Attributes or standard attributes exercised: noipa, zero_call_used_regs("skip", zero_call_used_regs("used-gpr-arg", zero_call_used_regs("used-gpr", zero_call_used_regs("used-arg", zero_call_used_regs("used", and 4 more.

## Control flow
Execution starts from __attribute__, main when the harness compiles, runs, or imports this file. Visible control constructs include 1 if, 10 return.

## Dependencies
Direct includes: <assert.h>. Forward or external APIs referenced in this file: return, assert.

## Integration points
DejaGnu action: run. Primary harness options: -O2. Skip gates: not implemented" { ! { i?86*-*-* x86_64*-*-* sparc*-*-* aarch64*-*-* nvptx*-*-* s390*-*-* loongarch64*-*-*. The test contract is encoded inline in `zero-scratch-regs-10.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Backend-specific register-zeroing behavior varies by target and leaf/non-leaf analysis, so target gating and codegen drift are the main regression risks. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 93 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-skip-if markers, 2 function bodies.
