# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp97.c

## Purpose
This file is a tree-SSA value-range propagation regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR tree-optimization/64454.

## Important APIs/data structures
Defined functions or entrypoints: `f`, `g`. Builtin interfaces touched: `__builtin_unreachable`. Important called APIs: `__builtin_unreachable`.

## Control flow
The primary definitions are `f`, `g`. Conditional branches distinguish expected and regressed compiler behavior.

## Dependencies
Builtin support relied upon: `__builtin_unreachable`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. It is tied to GCC internal dumps or assembler output, so pass naming and emitted textual markers are part of the test contract. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn. Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle.

## Test/build signals
Key DejaGnu and build signals are `dg-options`: `"-O2 -fdump-tree-vrp1"`.
