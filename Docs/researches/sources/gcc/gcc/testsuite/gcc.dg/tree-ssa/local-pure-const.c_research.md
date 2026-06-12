# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/local-pure-const.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises local pure/const function discovery. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `t`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `t`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `t`: branches on conditional tests; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O1 -fdump-tree-local-pure-const1`.
- Named GCC tree dump dependencies: `local-pure-const1`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `local-pure-const1`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O1 -fdump-tree-local-pure-const1`.
- Final assertions:
- `tree dump count check "local or readonly memory is OK" 1 "local-pure-const1"`
- `tree dump count check "found to be const" 1 "local-pure-const1"`
