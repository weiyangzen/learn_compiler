# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-compare-1.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- No external library API is central; the test relies on small local functions, GCC builtins, and DejaGnu directives.

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): original.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) original, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O2 -fdump-tree-original" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times "b == a" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "c == d" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "e == -5" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "f == -6" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "h < g" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "j >= i" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "k >= -3" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "l < -2" 1 "original" } } */
