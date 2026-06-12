# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-bitand-2.c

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
- Options/feature gates: /* { dg-options "-fdump-tree-original" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times "\& 3" 0 "original" } } */ /* { dg-final { scan-tree-dump-times "\& 4" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "return 0" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "return 1" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "return 2" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "return 3" 1 "original" } } */
