# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ifc-8.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises if-conversion and CFG predication. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `test`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `test`.
- Macros shaping the test surface: `LEN`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `test`: branches on conditional tests; iterates with explicit loops; moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-Ofast -fdump-tree-ifcvt-details-blocks`.
- Named GCC tree dump dependencies: `ifcvt-details-blocks`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `ifcvt-details-blocks`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-Ofast -fdump-tree-ifcvt-details-blocks`.
- Final assertions:
- `tree dump count check "Applying if-conversion" 1 "ifcvt"`
- `tree dump count check "Invalid sum of outgoing probabilities 200.0" 1 "ifcvt"`
- `tree dump count check "Invalid sum of incoming counts" 1 "ifcvt"`
