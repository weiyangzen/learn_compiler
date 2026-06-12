# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp98.c

## Purpose
This file is a tree-SSA value-range propagation regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on must fold use of t1 into use of b, as b is no wider than word_mode..

## Important APIs/data structures
Defined functions or entrypoints: `foo`. Named data structures include typedefs `bigger_than_word`. Compiler attributes exercised: `mode(word`. Important called APIs: `mode`.

## Control flow
The primary definitions are `foo`. Conditional branches distinguish expected and regressed compiler behavior.

## Dependencies
Direct includes: `<stdint.h>`, `<limits.h>`. Target gating is part of the contract via `int128`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. It is tied to GCC internal dumps or assembler output, so pass naming and emitted textual markers are part of the test contract. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn. Attribute handling is significant here; changes around `mode(word` could alter the result.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-Os -fdisable-tree-evrp -fdump-tree-vrp1-details"`; `dg-require-effective-target`: `int128`.
