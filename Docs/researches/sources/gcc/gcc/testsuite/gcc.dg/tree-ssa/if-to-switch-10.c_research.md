# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/if-to-switch-10.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises if-chain to switch conversion. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `main`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `main`.
- File-scope state used to anchor optimization effects: `global`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `main`: branches on conditional tests; calls `foo`; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-iftoswitch-optimized --param case-values-threshold=5`.
- Named GCC tree dump dependencies: `iftoswitch-optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `iftoswitch-optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-iftoswitch-optimized --param case-values-threshold=5`.
- Final assertions:
- `tree dump text check "Canonical GIMPLE case clusters: 1 2 3 4 5" "iftoswitch"`
- `tree dump text check "Condition chain with \[^\n\r]\* BBs transformed into a switch statement." "iftoswitch"`
