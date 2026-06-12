# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-compare-3.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- Headers: #include <limits.h>

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- C headers directly included by the test: #include <limits.h>.
- Depends on GCC dump infrastructure for pass(es): cfg.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) cfg, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O2 -fdump-tree-cfg" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times "this_comparison_is_false" 0 "cfg" } } */ /* { dg-final { scan-tree-dump-times "this_comparison_is_true" 6 "cfg" } } */ /* { dg-final { scan-tree-dump-times "this_comparison_is_not_decidable" 12 "cfg" } } */ /* { dg-final { scan-tree-dump-times "if " 12 "cfg" } } */
