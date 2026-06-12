# Research: sources/gcc/gcc/testsuite/gcc.dg/float_opposite_arm-1.c

## Purpose
Guards against incorrectly collapsing opposite-sense floating comparisons when NaNs are possible.

## Important APIs/Data Structures
- No external library API is central; the test relies on small local functions, GCC builtins, and DejaGnu directives.

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- DejaGnu target/config dependencies: /* { dg-add-options ieee } */
- Depends on GCC dump infrastructure for pass(es): original, optimized.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) original, optimized, so changes in pass naming or dump formatting can affect it even if code generation stays correct.
- The `ieee` testsuite option ties the file to targets and option sets that preserve IEEE floating semantics closely enough for the expected behavior.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-O1 -fdump-tree-original -fdump-tree-optimized" } */ /* { dg-add-options ieee } */
- Post-build signals: /* { dg-final { scan-tree-dump "possiblyNAN > 2.0e.0" "original" } } */ /* { dg-final { scan-tree-dump "possiblyNAN_\[0-9\]+.D. > 2.0e.0" "optimized" } } */ /* { dg-final { scan-tree-dump "possiblyNAN <= 2.0e.0" "original" } } */ /* { dg-final { scan-tree-dump "possiblyNAN_\[0-9\]+.D. <= 2.0e.0" "optimized" } } */
