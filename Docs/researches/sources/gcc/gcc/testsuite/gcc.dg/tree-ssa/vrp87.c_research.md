# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp87.c

## Purpose
This file is a tree-SSA value-range propagation regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on setting LOGICAL_OP_NON_SHORT_CIRCUIT to 0 leads to two conditional jumps when evaluating an && condition..

## Important APIs/data structures
Defined functions or entrypoints: `bitmap_elt_ior`, `bitmap_ior_into`. Named data structures include typedefs `bitmap`, `const_bitmap`, `BITMAP_WORD`, structs `bitmap_element_def`, `bitmap_head_def`.

## Control flow
The primary definitions are `bitmap_elt_ior`, `bitmap_ior_into`. Conditional branches distinguish expected and regressed compiler behavior. Loops are present, keeping values live across iterations and exercising dataflow through backedges.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. It is tied to GCC internal dumps or assembler output, so pass naming and emitted textual markers are part of the test contract. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-O2 -fdump-tree-fre1-details --param logical-op-non-short-circuit=1"`.
