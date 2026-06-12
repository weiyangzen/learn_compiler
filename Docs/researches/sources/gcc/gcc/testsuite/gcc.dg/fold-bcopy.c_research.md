# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-bcopy.c

## Purpose
Verifies lowering and elimination of BSD memory builtins such as `bcopy`, `bcmp`, and `bzero`.

## Important APIs/Data Structures
- Builtins: __builtin_bcmp, __builtin_bcopy, __builtin_bzero

## Control Flow
Each helper function is written in a source form that should simplify during a named GCC pass. The DejaGnu `scan-tree-dump` directives, not runtime behavior, are the real control-flow oracle.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): lower.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) lower, so changes in pass naming or dump formatting can affect it even if code generation stays correct.
- This file specifically exercises builtin lowering before later optimization passes, so it sits at the boundary between front-end builtin recognition and middle-end simplification.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.
- Builtin-specific expectations can fail if GCC changes canonical internal builtins or lowers the operation earlier or later than this test assumes.

## Test/Build Signals
- Mode: { dg-do compile }
- Options/feature gates: { dg-options "-O1 -Wall -fdump-tree-lower" } */
- Post-build signals: { dg-final { scan-tree-dump-not "bcmp|bcopy|bzero" "lower" } } { dg-final { scan-tree-dump-times "memcmp|memmove|memset" 3 "lower" } } { dg-final { scan-tree-dump-times "memmove \\(dst, src" 1 "lower" } }  */
