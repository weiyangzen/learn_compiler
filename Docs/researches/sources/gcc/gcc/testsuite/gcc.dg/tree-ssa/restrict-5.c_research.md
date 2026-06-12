# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/restrict-5.c

## Purpose
This file is a `restrict`-driven alias analysis regression testcase under `gcc.dg/tree-ssa`, with `restrict-5.c` serving as the reduced input that fixes one optimizer behavior in place. It pins down alias reasoning driven by `restrict`, so load/store motion only happens when non-aliasing can be proven. DejaGnu executes it as compile. The inline option contract enables -O -fno-strict-aliasing -fdump-tree-lim2-details. Its success criteria are anchored to tree dumps such as lim2, lim2-details.

## Important APIs/data structures
- Callable surface: f, g.
- Attribute spellings: always_inline.
- The central API surface is usually a small function over pointers or locals where aliasing and overwrite order define the optimization legality.

## Control flow
Execution-relevant entrypoints in the file are f, g. Visible control constructs include 1 `for`.

## Dependencies
Attribute syntax dependencies: always_inline. Compiler flag dependencies: -O -fno-strict-aliasing -fdump-tree-lim2-details. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include lim2, lim2-details. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/restrict-5.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
Alias-analysis regressions are sensitive to front-end qualifiers, points-to precision, and pass ordering that changes when non-aliasing becomes provable.

## Test/build signals
Build/test signal summary: 23 source lines, 567 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 2 function-like entrypoint(s), dump coverage for lim2, lim2-details, attribute coverage, directive-driven tree-SSA regression coverage.
