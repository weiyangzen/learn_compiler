# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/flatten-2.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises CFG flattening or flatten attribute effects. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `direct`, `indirect1`, `indirect`, `doubleindirect2`, `doubleindirect1`, `doubleindirect`, `subcycle2`, `subcycle1`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `direct`, `indirect1`, `indirect`, `doubleindirect2`, `doubleindirect1`, `doubleindirect`, `subcycle2`, `subcycle1`, `subcycle`, `doublesubcycle3`, `doublesubcycle2`, `doublesubcycle1`.
- External declarations supplied by the harness/runtime: `do_something_usefull`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `direct`: performs straight-line computation to expose a specific optimization pattern.
- `indirect1`: calls `indirect`.
- `indirect`: calls `indirect1`.
- `doubleindirect2`: calls `doubleindirect`, `do_something_usefull`.
- `doubleindirect1`: calls `doubleindirect2`.
- `doubleindirect`: calls `doubleindirect1`.
- `subcycle2`: calls `subcycle1`, `do_something_usefull`.
- `subcycle1`: calls `subcycle2`.
- `subcycle`: calls `subcycle1`.
- `doublesubcycle3`: calls `doublesubcycle1`, `do_something_usefull`.
- `doublesubcycle2`: calls `doublesubcycle3`.
- `doublesubcycle1`: calls `doublesubcycle2`.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fno-early-inlining`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It relies on the optimizer pipeline without pinning the result to a named tree-dump pass.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fno-early-inlining`.
- Final assertions:
- `assembler text check "cycle\[123\]\[: \t\n\]"`
- `assembler absence check "indirect\[12\]\[: \t\n\]"`
