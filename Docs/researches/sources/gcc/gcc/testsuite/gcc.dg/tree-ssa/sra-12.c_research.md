# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-12.c

## Purpose
This file is a scalar replacement of aggregates regression testcase under `gcc.dg/tree-ssa`, with `sra-12.c` serving as the reduced input that fixes one optimizer behavior in place. It pushes SRA to scalarize fields, remove dead aggregate traffic, and preserve observable copies or escape behavior. DejaGnu executes it as compile. The inline option contract enables -O1 --param sra-max-scalarization-size-Ospeed=16 -fdump-tree-release_ssa. Its success criteria are anchored to tree dumps such as release_ssa.

## Important APIs/data structures
- Callable surface: foo.
- Struct types: S.
- The key structures are loop indices, aggregate objects, and pointer expressions whose exact SSA form determines whether the pass fires.

## Control flow
Execution-relevant entrypoints in the file are foo. Statement-level control flow is intentionally shallow. The runtime shape is usually a sequence of aggregate assignments, field stores, and field reads that SRA should break into scalars.

## Dependencies
Compiler flag dependencies: -O1 --param sra-max-scalarization-size-Ospeed=16 -fdump-tree-release_ssa. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include release_ssa. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-12.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
SRA tests are exposed to escape analysis and ABI-sensitive aggregate handling, so seemingly unrelated refactors can change scalarization legality.

## Test/build signals
Build/test signal summary: 23 source lines, 415 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 1 function-like entrypoint(s), dump coverage for release_ssa, directive-driven tree-SSA regression coverage.
