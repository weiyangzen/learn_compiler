# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp95.c

## Purpose
This file is a tree-SSA value-range propagation regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR tree-optimization/64322.

## Important APIs/data structures
Defined functions or entrypoints: `foo`, `bar`, `baz`, `range`. Important called APIs: `link_error`, `required_check`.

## Control flow
The primary definitions are `foo`, `bar`, `baz`, `range`. Conditional branches distinguish expected and regressed compiler behavior. The negative path calls `link_error`, turning impossible value combinations into a link-time failure.

## Dependencies
External declarations or helpers: `void link_error ()`, `void required_check ()`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. It is tied to GCC internal dumps or assembler output, so pass naming and emitted textual markers are part of the test contract. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-O2 -fdump-tree-vrp1"`.
