# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-condneg-2.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- Macros/data definitions: INT_MIN  (-__INT_MAX__ - 1)

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): optimized.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) optimized, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Target specificity is high: the expected result depends on format macros, integer width, endianness, or other machine properties.
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O2 -ftrapv -fdump-tree-optimized" } */
- Post-build signals: /* { dg-final { scan-tree-dump-not "goto" "optimized" } } */
