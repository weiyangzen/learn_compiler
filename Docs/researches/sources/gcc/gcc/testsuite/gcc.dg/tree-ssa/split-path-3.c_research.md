# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/split-path-3.c

## Purpose
This file is a split-path control-flow optimization regression testcase under `gcc.dg/tree-ssa`, with `split-path-3.c` serving as the reduced input that fixes one optimizer behavior in place. It constructs branches that the split-path pass or later CFG cleanup should duplicate or simplify into better path-sensitive SSA. DejaGnu executes it as compile. The inline option contract enables -O2 -fsplit-paths -fdump-tree-split-paths-details -w. Its success criteria are anchored to tree dumps such as split-paths-details.

## Important APIs/data structures
- Callable surface: vec_assert_fail, VEC_int_base_space, VEC_int_base_quick_push, VEC, vec_heap_o_reserve, VEC_int_base_length, VEC_int_heap_reserve, and 7 more.
- Struct types: VEC_int_base, VEC_int_heap, bitmap_head_def.
- Typedef names: bitmap.
- File-scope objects or declaration anchors: bitmap, VEC_int_base, VEC_int_heap, bitmap_head, bitmap_iterator.
- Attribute spellings: __noreturn__.
- GCC builtins referenced directly: __builtin_offsetof.

## Control flow
Execution-relevant entrypoints in the file are vec_assert_fail, VEC_int_base_space, VEC_int_base_quick_push, VEC, vec_heap_o_reserve, VEC_int_base_length, VEC_int_heap_reserve, and 7 more. Visible control constructs include 1 `if`, 1 `for`, 1 `while`, 2 `return`. The code sets up a branch pattern where duplicating or splitting a path should expose a simpler SSA graph to later passes.

## Dependencies
Attribute syntax dependencies: __noreturn__. Builtin dependencies: __builtin_offsetof. Compiler flag dependencies: -O2 -fsplit-paths -fdump-tree-split-paths-details -w. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include split-paths-details. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/split-path-3.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
CFG duplication and path-splitting heuristics can change across optimizer tuning, making exact dump expectations somewhat fragile.

## Test/build signals
Build/test signal summary: 97 source lines, 2783 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 14 function-like entrypoint(s), dump coverage for split-paths-details, builtin coverage, attribute coverage, directive-driven tree-SSA regression coverage.
