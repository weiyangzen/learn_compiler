# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-4.c

## Purpose
This file is a scalar replacement of aggregates regression testcase under `gcc.dg/tree-ssa`, with `sra-4.c` serving as the reduced input that fixes one optimizer behavior in place. It pushes SRA to scalarize fields, remove dead aggregate traffic, and preserve observable copies or escape behavior. DejaGnu executes it as compile. The inline option contract enables -O1 -fdump-tree-optimized -w, -O1 -fdump-tree-optimized -w -msse. Its success criteria are anchored to tree dumps such as optimized.

## Important APIs/data structures
- Callable surface: vector_size, f.
- Preprocessor macros: vector.
- Struct types: vt.
- Attribute spellings: vector_size(16.
- The key structures are loop indices, aggregate objects, and pointer expressions whose exact SSA form determines whether the pass fires.

## Control flow
Execution-relevant entrypoints in the file are vector_size, f. Visible control constructs include 1 `return`. The runtime shape is usually a sequence of aggregate assignments, field stores, and field reads that SRA should break into scalars.

## Dependencies
Attribute syntax dependencies: vector_size(16. Compiler flag dependencies: -O1 -fdump-tree-optimized -w, -O1 -fdump-tree-optimized -w -msse. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include optimized. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-4.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
SRA tests are exposed to escape analysis and ABI-sensitive aggregate handling, so seemingly unrelated refactors can change scalarization legality.

## Test/build signals
Build/test signal summary: 24 source lines, 522 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), 1 `dg-final` marker(s), 2 function-like entrypoint(s), 1 macro definition(s), dump coverage for optimized, attribute coverage, directive-driven tree-SSA regression coverage.
