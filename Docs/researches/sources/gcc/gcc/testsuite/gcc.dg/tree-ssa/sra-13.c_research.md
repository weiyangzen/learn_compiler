# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-13.c

## Purpose
This file is a scalar replacement of aggregates regression testcase under `gcc.dg/tree-ssa`, with `sra-13.c` serving as the reduced input that fixes one optimizer behavior in place. It pushes SRA to scalarize fields, remove dead aggregate traffic, and preserve observable copies or escape behavior. DejaGnu executes it as run. The inline option contract enables -O1.

## Important APIs/data structures
- Callable surface: foo, bar, main, __builtin_abort.
- Struct types: A, B.
- File-scope objects or declaration anchors: gi, gl, gu2.
- Attribute spellings: noinline, noclone.
- GCC builtins referenced directly: __builtin_abort.
- The key structures are loop indices, aggregate objects, and pointer expressions whose exact SSA form determines whether the pass fires.

## Control flow
Execution-relevant entrypoints in the file are foo, bar, main, __builtin_abort. Visible control constructs include 13 `if`, 3 `return`. The runtime shape is usually a sequence of aggregate assignments, field stores, and field reads that SRA should break into scalars.

## Dependencies
Attribute syntax dependencies: noinline, noclone. Builtin dependencies: __builtin_abort. Compiler flag dependencies: -O1. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-13.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
SRA tests are exposed to escape analysis and ABI-sensitive aggregate handling, so seemingly unrelated refactors can change scalarization legality.

## Test/build signals
Build/test signal summary: 114 source lines, 1453 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 4 function-like entrypoint(s), builtin coverage, attribute coverage, directive-driven tree-SSA regression coverage.
