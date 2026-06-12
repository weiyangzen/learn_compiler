# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-105.c

## Purpose
This file is an SSA full redundancy elimination regression testcase under `gcc.dg/tree-ssa`, with `ssa-fre-105.c` serving as the reduced input that fixes one optimizer behavior in place. It validates that equivalent expressions are reused or replaced from dominating values at the FRE stage. DejaGnu executes it as compile. The inline option contract enables -O -fno-tree-sra -fdump-tree-fre1-details. Its success criteria are anchored to tree dumps such as fre1, fre1-details.

## Important APIs/data structures
- Callable surface: f, l, g.
- Struct types: s1, s3, s2.

## Control flow
Execution-relevant entrypoints in the file are f, l, g. Statement-level control flow is intentionally shallow. The code computes the same value along dominating paths so FRE can substitute a previously available SSA name.

## Dependencies
Compiler flag dependencies: -O -fno-tree-sra -fdump-tree-fre1-details. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 2 time(s). Dump-stage integration points include fre1, fre1-details. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-105.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
FRE tests often couple to precise SSA naming and value-availability reasoning, so harmless internal rewrites may alter dump text.

## Test/build signals
Build/test signal summary: 33 source lines, 501 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s), 3 function-like entrypoint(s), dump coverage for fre1, fre1-details, directive-driven tree-SSA regression coverage.
