# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/evrp21.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises early value-range propagation and path-range reasoning. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `f2`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `f2`.
- External declarations supplied by the harness/runtime: `vrp_keep`, `vrp_kill`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `f2`: branches on conditional tests; calls `vrp_keep`, `vrp_kill`.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-evrp`.
- Named GCC tree dump dependencies: `evrp`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `evrp`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-evrp`.
- Final assertions:
- `tree dump count check "vrp_keep \\(" 1 "evrp"`
- `tree dump count check "vrp_kill \\(" 0 "evrp"`
