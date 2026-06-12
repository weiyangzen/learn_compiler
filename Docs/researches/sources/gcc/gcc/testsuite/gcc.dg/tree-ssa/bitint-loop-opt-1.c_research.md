# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bitint-loop-opt-1.c

PR context: `tree-optimization/124061`.

## Purpose
Verifies SCCP final-value replacement for a simple `_BitInt(64)` counted loop on targets that support `_BitInt`.

## Important APIs/Data Structures
- Important type/API: `_BitInt(64)` plus the `bitint` effective-target gate and SCCP dump scanning.

## Control Flow
The only control-flow construct is a counted `for` loop from zero up to `limit`. The test expects SCCP/final-value replacement to prove the post-loop value of `i` and record that in the `sccp` dump.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Target gating and environment assumptions: { dg-do compile { target bitint } }.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-sccp" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- Target-specific type support is part of the risk surface here; changes in vector lowering or `_BitInt` enablement can fail the test even when generic scalar optimizations are unchanged.

## Test/Build Signals
- Harness directives: { dg-do compile { target bitint } } | { dg-options "-O2 -fdump-tree-sccp" }.
- Primary verification signals: { dg-final { scan-tree-dump "final value replacement:"  sccp } }.
