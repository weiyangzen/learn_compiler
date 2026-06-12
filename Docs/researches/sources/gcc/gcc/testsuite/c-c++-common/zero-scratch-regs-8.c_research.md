# Research: sources/gcc/gcc/testsuite/c-c++-common/zero-scratch-regs-8.c

## Purpose
This file contributes GCC testsuite coverage for zero-call-used-regs attribute and backend code-generation contracts. It belongs to the `zero-scratch-regs` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- The file is intentionally minimal and uses directives, declarations, and a small expression surface to trigger compiler behavior.

## Control flow
The testcase is mostly expression-driven and relies on top-level declarations or initializers rather than deep runtime control flow. Visible control constructs include 1 if.

## Dependencies
Direct includes: "zero-scratch-regs-1.c".

## Integration points
DejaGnu action: run. Primary harness options: -O2 -fzero-call-used-regs=all-arg. Skip gates: not implemented" { ! { i?86*-*-* x86_64*-*-* sparc*-*-* aarch64*-*-* arm*-*-* nvptx*-*-* s390*-*-* loongarch64*-*-*. The test contract is encoded inline in `zero-scratch-regs-8.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Backend-specific register-zeroing behavior varies by target and leaf/non-leaf analysis, so target gating and codegen drift are the main regression risks.

## Test/build signals
Build/test signals visible in the file: 5 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-skip-if markers.
