# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/dup_compare_cond-3.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises duplicate-compare conditional simplification. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `__GIMPLE`. It also preserves regression context via `PR tree-optimization/116101`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `__GIMPLE`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `__GIMPLE`: returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-fgimple -O2 -fno-tree-ter -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/116101`.
- Optimization/build flags of note: `-fgimple -O2 -fno-tree-ter -fdump-tree-optimized`.
- Final assertions:
- `tree dump count check " == " 1 "optimized"`
