# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmpbit-6.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises boolean comparison combinations expressed with bitwise operators. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `iu`, `is`. It also preserves regression context via `PR tree-optimization/106164`, `PR tree-optimization/111456`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `iu`, `is`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `iu`: returns a computed value.
- `is`: returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/106164`, `PR tree-optimization/111456`.
- Optimization/build flags of note: `-O2 -fdump-tree-optimized`.
- Final assertions:
- `tree dump count check "return 0" 2 "optimized"`
