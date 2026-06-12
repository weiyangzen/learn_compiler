# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmpbit-4.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises boolean comparison combinations expressed with bitwise operators. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `g`, `g0`, `gb`, `gb0`, `gbi`, `gbi0`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `g`, `g0`, `gb`, `gb0`, `gbi`, `gbi0`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `g`: returns a computed value.
- `g0`: returns a computed value.
- `gb`: returns a computed value.
- `gb0`: returns a computed value.
- `gbi`: returns a computed value.
- `gbi0`: returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-optimized-raw`.
- Named GCC tree dump dependencies: `optimized-raw`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized-raw`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-optimized-raw`.
- Final assertions:
- `tree dump count check "le_expr, " 3 "optimized"`
- `tree dump count check "gt_expr, " 1 "optimized"`
- `tree dump absence check "bit_xor_expr, " "optimized"`
- `tree dump count check "bit_and_expr, " 6 "optimized"`
- `tree dump count check "bit_not_expr, " 2 "optimized"`
