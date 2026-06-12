# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-longjmp-1.c

## Purpose
This file is a scalar replacement of aggregates regression testcase under `gcc.dg/tree-ssa`, with `sra-longjmp-1.c` serving as the reduced input that fixes one optimizer behavior in place. It pushes SRA to scalarize fields, remove dead aggregate traffic, and preserve observable copies or escape behavior. DejaGnu executes it as run. The inline option contract enables -O2 -fdump-tree-sra. Its success criteria are anchored to tree dumps such as sra.

## Important APIs/data structures
- Callable surface: crazy_alloc_s, longjmp, __builtin_memcpy, process, foo, setjmp, main, and 1 more.
- Struct types: S.
- File-scope objects or declaration anchors: the_jmpbuf, vs, buf.
- Attribute spellings: noinline, noipa.
- GCC builtins referenced directly: __builtin_memcpy, __builtin_abort.
- The key structures are loop indices, aggregate objects, and pointer expressions whose exact SSA form determines whether the pass fires.

## Control flow
Execution-relevant entrypoints in the file are crazy_alloc_s, longjmp, __builtin_memcpy, process, foo, setjmp, main, and 1 more. Visible control constructs include 5 `if`, 1 `for`, 1 `while`, 5 `return`. The runtime shape is usually a sequence of aggregate assignments, field stores, and field reads that SRA should break into scalars.

## Dependencies
Direct includes: <setjmp.h>. Attribute syntax dependencies: noinline, noipa. Builtin dependencies: __builtin_memcpy, __builtin_abort. Compiler flag dependencies: -O2 -fdump-tree-sra. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework. Target/runtime gates: dg-require-effective-target: indirect_jumps.

## Integration points
`dg-require-effective-target` appears 1 time(s). `dg-final` appears 1 time(s). Dump-stage integration points include sra. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/sra-longjmp-1.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
Target gating shows architecture, runtime, or option sensitivity outside the pure source logic. SRA tests are exposed to escape analysis and ABI-sensitive aggregate handling, so seemingly unrelated refactors can change scalarization legality.

## Test/build signals
Build/test signal summary: 87 source lines, 1295 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-final` marker(s), 1 direct include(s), 8 function-like entrypoint(s), dump coverage for sra, builtin coverage, attribute coverage, directive-driven tree-SSA regression coverage.
