# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-isfinite-1.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- Builtins: __builtin_finite, __builtin_finitef, __builtin_finitel

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- DejaGnu target/config dependencies: /* { dg-require-effective-target inf } */
- Depends on GCC dump infrastructure for pass(es): optimized.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) optimized, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.
- Builtin-specific expectations can fail if GCC changes canonical internal builtins or lowers the operation earlier or later than this test assumes.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O2 -fdump-tree-optimized" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times "_finite" 0 "optimized" } } */ /* { dg-final { scan-tree-dump-times " u> " 0 "optimized" } } */
