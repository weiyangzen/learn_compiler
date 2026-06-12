# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-eqandshift-1.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- Macros/data definitions: INT_BITS 16, INT_BITS 32, INT_BITS 64

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): original.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) original, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Target specificity is high: the expected result depends on format macros, integer width, endianness, or other machine properties.
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O2 -fdump-tree-original" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times "\\(a \& 8\\) != 0" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "\\(b \& 32\\) != 0" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "c >> 3 \& 1" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "d >> 3 \& 4" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "e < 0" 1 "original" } } */ /* { dg-final { scan-tree-dump-times "if \\(0\\)" 1 "original" } } */
