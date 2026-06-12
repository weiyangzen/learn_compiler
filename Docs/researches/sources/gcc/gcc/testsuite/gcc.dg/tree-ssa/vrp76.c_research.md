# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp76.c

## Purpose
This file is a tree-SSA value-range propagation regression test in GCC's `gcc.dg` testsuite. It is exercised in `link` mode. It is centered on based on f3 from vrp63.c, but with switch instead of if-chain. This test tests the propagation of an anti-range in a switch statement..

## Important APIs/data structures
Defined functions or entrypoints: `f3`, `main`. Important called APIs: `link_error`.

## Control flow
The primary definitions are `f3`, `main`. `main` is the harness entrypoint. Conditional branches distinguish expected and regressed compiler behavior. Selection logic is expressed through a switch-like dispatch pattern. The negative path calls `link_error`, turning impossible value combinations into a link-time failure.

## Dependencies
External declarations or helpers: `void link_error (void)`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. The test reaches the link stage so impossible optimization outcomes can be exposed by unresolved or unexpectedly referenced symbols.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `link`; `dg-options`: `"-O2 -fno-tree-switch-conversion"`.
