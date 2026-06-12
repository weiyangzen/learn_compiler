# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-compare-2.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- Top-level functions: main

## Control Flow
A small runtime `main` executes hand-picked cases, calling `abort` on any mismatch. Passing execution demonstrates that compile-time folding preserved observable semantics.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): fre1.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) fre1, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O2 -fdump-tree-fre1" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times "Removing basic block" 2 "fre1" } } */
