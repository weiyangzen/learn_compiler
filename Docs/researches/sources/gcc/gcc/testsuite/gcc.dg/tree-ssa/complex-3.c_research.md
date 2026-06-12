# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/complex-3.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises complex arithmetic lowering and optimization. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `real_part`, `real_part_2`, `imag_part`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `real_part`, `real_part_2`, `imag_part`.
- Declared types or aggregate carriers: `COMPLEX_FLOAT`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `real_part`: returns a computed value.
- `real_part_2`: returns a computed value.
- `imag_part`: returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O -fdump-tree-optimized`.
- Final assertions:
- `tree dump count check "REALPART_EXPR" 2 "optimized"`
- `tree dump count check "IMAGPART_EXPR" 1 "optimized"`
