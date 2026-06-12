# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/factor_op_phi-2.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises factoring operations through PHI nodes. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `f`. It also preserves regression context via `PR tree-optimization/112418`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `f`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `f`: branches on conditional tests; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-phiopt1-details -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `phiopt1-details`, `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `phiopt1-details`, `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/112418`.
- Optimization/build flags of note: `-O2 -fdump-tree-phiopt1-details -fdump-tree-optimized`.
- Final assertions:
- `tree dump text check "changed to factor operation out from " "phiopt1"`
- `tree dump absence check "if " "phiopt1"`
- `tree dump count check "ABS_EXPR " 2 "phiopt1"`
- `tree dump absence check "if " "optimized"`
- `tree dump count check "ABS_EXPR " 2 "optimized"`
