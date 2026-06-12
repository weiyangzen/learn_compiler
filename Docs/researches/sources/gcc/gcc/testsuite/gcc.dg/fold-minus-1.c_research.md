# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-minus-1.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- Top-level functions: f, g
- Data structures: GCC vector types declared with `__attribute__((vector_size(...)))`.

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): gimple.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) gimple, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O -fdump-tree-gimple" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times "%" 1 "gimple"} } */ /* { dg-final { scan-tree-dump-times "~" 2 "gimple"} } */ /* { dg-final { scan-tree-dump-not "/" "gimple"} } */ /* { dg-final { scan-tree-dump-not "\\\+" "gimple"} } */ /* { dg-final { scan-tree-dump "{ -13, -13 }" "gimple"} } */
