# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/fold-xor-and-or.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises bitwise fold combinations around xor/and/or. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `cmp1`, `cmp2`, `cmp3`, `cmp4`, `cmp1_64`, `cmp2_64`, `cmp3_64`, `cmp4_64`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `cmp1`, `cmp2`, `cmp3`, `cmp4`, `cmp1_64`, `cmp2_64`, `cmp3_64`, `cmp4_64`.
- Declared types or aggregate carriers: `uint64_t`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `cmp1`: branches on conditional tests; returns a computed value.
- `cmp2`: branches on conditional tests; returns a computed value.
- `cmp3`: branches on conditional tests; returns a computed value.
- `cmp4`: branches on conditional tests; returns a computed value.
- `cmp1_64`: branches on conditional tests; returns a computed value.
- `cmp2_64`: branches on conditional tests; returns a computed value.
- `cmp3_64`: branches on conditional tests; returns a computed value.
- `cmp4_64`: branches on conditional tests; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O3 -fdump-tree-optimized --param logical-op-non-short-circuit=1`.
- Named GCC tree dump dependencies: `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O3 -fdump-tree-optimized --param logical-op-non-short-circuit=1`.
- Final assertions:
- `tree dump absence check "d1_\[0-9\]+.D. \\^ d2_\[0-9\]+.D." "optimized"`
