# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/forwprop-33.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises tree forward propagation. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `test1`: returns a computed value.
- `test2`: returns a computed value.
- `test3`: returns a computed value.
- `test4`: returns a computed value.
- `test5`: returns a computed value.
- `test6`: returns a computed value.
- `test7`: returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-forwprop3`.
- Named GCC tree dump dependencies: `forwprop3`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `forwprop3`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-forwprop3`.
- Final assertions:
- `tree dump text check "\\^ 40961" "forwprop3"`
- `tree dump text check "\\| 32773" "forwprop3"`
- `tree dump text check "\\| 57457" "forwprop3"`
- `tree dump text check "\\^ 49153" "forwprop3"`
- `tree dump text check "\\^ 16385" "forwprop3"`
- `tree dump text check "\\| 32769" "forwprop3"`
- `tree dump text check "\\& 8191" "forwprop3"`
- `tree dump text check "\\& -7169" "forwprop3"`
