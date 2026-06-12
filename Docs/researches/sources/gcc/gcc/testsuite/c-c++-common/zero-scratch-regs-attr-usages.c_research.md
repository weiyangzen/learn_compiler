# Research: sources/gcc/gcc/testsuite/c-c++-common/zero-scratch-regs-attr-usages.c

## Purpose
This file contributes GCC testsuite coverage for zero-call-used-regs attribute and backend code-generation contracts. It belongs to the `zero-scratch-regs-attr-usages` testcase family and is exercised as a compile unit rather than as production library code.

## Important APIs/data structures
- Declared routine surface: __attribute__, return.
- Attributes or standard attributes exercised: zero_call_used_regs("all", zero_call_used_regs("gpr-arg-all", zero_call_used_regs(1.

## Control flow
The testcase is mostly expression-driven and relies on top-level declarations or initializers rather than deep runtime control flow. Visible control constructs include 2 return.

## Dependencies
Forward or external APIs referenced in this file: __attribute__, return.

## Integration points
DejaGnu action: compile. Primary harness options: -O2. The test contract is encoded inline in `zero-scratch-regs-attr-usages.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Backend-specific register-zeroing behavior varies by target and leaf/non-leaf analysis, so target gating and codegen drift are the main regression risks. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 16 source lines, 1 dg-do markers, 1 dg-options markers, 3 dg-error markers.
