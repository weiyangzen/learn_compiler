# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/copy-prop-aggregate-sra-1.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises aggregate copy propagation and scalar replacement interactions. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `p1`, `h`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `p1`, `h`.
- Declared types or aggregate carriers: `s1`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `p1`: calls `p`.
- `h`: calls `p1`, `g`.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O1 -fdump-tree-forwprop1-details  -fdump-tree-esra-details`.
- Named GCC tree dump dependencies: `forwprop1-details`, `esra-details`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `forwprop1-details`, `esra-details`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O1 -fdump-tree-forwprop1-details  -fdump-tree-esra-details`.
- Final assertions:
- `tree dump count check "after previous" 1 "forwprop1"`
- `tree dump count check "Removing dead store stmt inner = outer" 1 "forwprop1"`
- `tree dump count check "Disqualifying inner" 2 "esra"`
- `tree dump count check "Disqualifying outer" 1 "esra"`
