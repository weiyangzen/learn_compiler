# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ldist-pr45948.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises loop distribution and memory partitioning. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `foo`.
- External declarations supplied by the harness/runtime: `bar`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: branches on conditional tests; iterates with explicit loops; calls `bar`; returns a computed value; moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -ftree-loop-distribution -ftree-loop-distribute-patterns -fdump-tree-ldist-details -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `ldist-details`, `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `ldist-details`, `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -ftree-loop-distribution -ftree-loop-distribute-patterns -fdump-tree-ldist-details -fdump-tree-optimized`.
- Final assertions:
- `tree dump text check "distributed: split to 0 loops and 1 library calls" "ldist"`
- `tree dump count check "generated memset zero" 1 "ldist"`
- `tree dump count check "int a" 0 "optimized"`
