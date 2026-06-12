# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-11.c

## Purpose
This file is a scalar replacement of aggregates regression testcase under `gcc.dg/tree-ssa`, with `sra-11.c` serving as the reduced input that fixes one optimizer behavior in place. It pushes SRA to scalarize fields, remove dead aggregate traffic, and preserve observable copies or escape behavior. DejaGnu executes it as compile. The inline option contract enables -O1 -fdump-tree-esra-details. Its success criteria are anchored to tree dumps such as esra, esra-details.

## Important APIs/data structures
- Callable surface: bar, foo1, foo2.
- Struct types: S.
- File-scope objects or declaration anchors: g.
- The key structures are loop indices, aggregate objects, and pointer expressions whose exact SSA form determines whether the pass fires.

## Control flow
Execution-relevant entrypoints in the file are bar, foo1, foo2. Visible control constructs include 2 `return`. The runtime shape is usually a sequence of aggregate assignments, field stores, and field reads that SRA should break into scalars.

## Dependencies
Compiler flag dependencies: -O1 -fdump-tree-esra-details. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 2 time(s). Dump-stage integration points include esra, esra-details. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-11.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
SRA tests are exposed to escape analysis and ABI-sensitive aggregate handling, so seemingly unrelated refactors can change scalarization legality.

## Test/build signals
Build/test signal summary: 32 source lines, 516 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s), 3 function-like entrypoint(s), dump coverage for esra, esra-details, directive-driven tree-SSA regression coverage.
