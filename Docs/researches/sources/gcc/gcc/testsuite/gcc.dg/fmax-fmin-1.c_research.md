# Research: sources/gcc/gcc/testsuite/gcc.dg/fmax-fmin-1.c

## Purpose
Checks common-subexpression style folding of symmetric `fmax`/`fmin` calls so duplicate builtins are merged in the optimized dump.

## Important APIs/Data Structures
- Builtins: __builtin_fmax, __builtin_fmin
- Top-level functions: f1, f2

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): optimized.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) optimized, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.
- Builtin-specific expectations can fail if GCC changes canonical internal builtins or lowers the operation earlier or later than this test assumes.

## Test/Build Signals
- Options/feature gates: /* { dg-options "-O -fdump-tree-optimized" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times {__builtin_fmax} 1 "optimized" } } */ /* { dg-final { scan-tree-dump-times {__builtin_fmin} 1 "optimized" } } */
