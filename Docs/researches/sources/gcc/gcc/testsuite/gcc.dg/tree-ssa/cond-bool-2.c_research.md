# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cond-bool-2.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises boolean-condition simplification. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `nand`, `f`. It also preserves regression context via `PR tree-optimization/95929`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `nand`, `f`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `nand`: returns a computed value.
- `f`: calls `nand`; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 --param logical-op-non-short-circuit=1 -fdump-tree-optimized-raw`.
- Named GCC tree dump dependencies: `optimized-raw`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized-raw`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/95929`.
- Optimization/build flags of note: `-O2 --param logical-op-non-short-circuit=1 -fdump-tree-optimized-raw`.
- Final assertions:
- `tree dump absence check "negate_expr, " "optimized"`
- `tree dump count check "ne_expr, " 2 "optimized"`
- `tree dump absence check "gimple_cond " "optimized"`
- `tree dump absence check "cond_expr, " "optimized"`
- `tree dump absence check "gimple_phi " "optimized"`
- `tree dump count check "bit_xor_expr, " 1 "optimized"`
- `tree dump count check "gimple_assign " 3 "optimized"`
