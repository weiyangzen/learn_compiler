# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmpbit-3.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises boolean comparison combinations expressed with bitwise operators. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `f`, `f1`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `f`, `f1`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `f`: returns a computed value.
- `f1`: returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-optimized-raw -fdump-tree-dse1-raw -fdump-tree-forwprop1`.
- Named GCC tree dump dependencies: `optimized-raw`, `dse1-raw`, `forwprop1`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized-raw`, `dse1-raw`, `forwprop1`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-optimized-raw -fdump-tree-dse1-raw -fdump-tree-forwprop1`.
- Final assertions:
- `tree dump absence check "gimple_cond " "optimized"`
- `tree dump absence check "gimple_phi " "optimized"`
- `tree dump count check "ne_expr|eq_expr, " 4 "optimized"`
- `tree dump count check "bit_xor_expr, " 2 "optimized"`
- `tree dump count check "gimple_assign " 6 "optimized"`
- `tree dump count check "ne_expr|eq_expr, " 4 "dse1"`
- `tree dump count check "bit_xor_expr, " 2 "dse1"`
- `tree dump count check "gimple_assign " 6 "dse1"`
