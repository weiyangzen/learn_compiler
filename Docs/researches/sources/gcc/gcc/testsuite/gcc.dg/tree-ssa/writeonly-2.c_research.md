# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/writeonly-2.c

## Purpose
This file is a tree-SSA dead-store and write-only analysis regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It checks that writes without later reads are treated precisely enough for optimization while preserving required side effects.

## Important APIs/data structures
Defined functions or entrypoints: `t`. Named data structures include structs `a`, `b`. Important called APIs: `foo`.

## Control flow
The primary definitions are `t`.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. It is tied to GCC internal dumps or assembler output, so pass naming and emitted textual markers are part of the test contract. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn. Volatile state appears in the source, so over-aggressive optimization could erase required side effects.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-O1 -fdump-tree-optimized -fno-ipa-reference-addressable"`.
