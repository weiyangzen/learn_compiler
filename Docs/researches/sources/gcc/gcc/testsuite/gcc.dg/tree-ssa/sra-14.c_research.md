# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-14.c

## Purpose
This file is a scalar replacement of aggregates regression testcase under `gcc.dg/tree-ssa`, with `sra-14.c` serving as the reduced input that fixes one optimizer behavior in place. It pushes SRA to scalarize fields, remove dead aggregate traffic, and preserve observable copies or escape behavior. DejaGnu executes it as run. The inline option contract enables -O1.

## Important APIs/data structures
- Callable surface: get_s, get_d, get_c, my_nop, foo, main, __builtin_abort.
- Struct types: S, Z.
- Attribute spellings: noinline, noclone.
- GCC builtins referenced directly: __builtin_abort.
- The key structures are loop indices, aggregate objects, and pointer expressions whose exact SSA form determines whether the pass fires.

## Control flow
Execution-relevant entrypoints in the file are get_s, get_d, get_c, my_nop, foo, main, __builtin_abort. Visible control constructs include 1 `if`, 1 `for`, 6 `return`. The runtime shape is usually a sequence of aggregate assignments, field stores, and field reads that SRA should break into scalars.

## Dependencies
Attribute syntax dependencies: noinline, noclone. Builtin dependencies: __builtin_abort. Compiler flag dependencies: -O1. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-14.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
SRA tests are exposed to escape analysis and ABI-sensitive aggregate handling, so seemingly unrelated refactors can change scalarization legality.

## Test/build signals
Build/test signal summary: 70 source lines, 822 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 7 function-like entrypoint(s), builtin coverage, attribute coverage, directive-driven tree-SSA regression coverage.
