# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/copy-headers-7.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises loop/header copying and CFG reshaping. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `is_sorted`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `is_sorted`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `is_sorted`: branches on conditional tests; iterates with explicit loops; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fno-tree-vrp -fdump-tree-ch2-details --param logical-op-non-short-circuit=0`.
- Named GCC tree dump dependencies: `ch2-details`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `ch2-details`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fno-tree-vrp -fdump-tree-ch2-details --param logical-op-non-short-circuit=0`.
- Final assertions:
- `tree dump text check "is now do-while loop" "ch2"`
- `tree dump count check "Conditional combines static and invariant" 0 "ch2"`
- `tree dump count check "Will elliminate invariant exit" 1 "ch2"`
- `tree dump count check "Will eliminate peeled conditional" 1 "ch2"`
- `tree dump count check "Will duplicate bb" 3 "ch2"`
