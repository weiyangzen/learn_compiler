# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/copy-prop-aggregate-struct-1.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises aggregate copy propagation and scalar replacement interactions. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `func_1`. It also preserves regression context via `PR tree-optimization/121841`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `func_1`.
- Declared types or aggregate carriers: `U2`.
- File-scope state used to anchor optimization effects: `g_283`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `func_1`: moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O1 -fdump-tree-forwprop1-details -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `forwprop1-details`, `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `forwprop1-details`, `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/121841`.
- Optimization/build flags of note: `-O1 -fdump-tree-forwprop1-details -fdump-tree-optimized`.
- Final assertions:
- `tree dump count check "after previous" 1 "forwprop1"`
- `tree dump absence check "removeme " "optimized"`
