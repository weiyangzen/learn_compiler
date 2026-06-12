# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmpeq-4.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises equality/inequality comparison folding. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `ltgt_eq`, `lteq_eq`, `ltne_eq`, `lege_eq`, `leeq_eq`, `lene_eq`. It also preserves regression context via `PR tree-optimization/107881`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `ltgt_eq`, `lteq_eq`, `ltne_eq`, `lege_eq`, `leeq_eq`, `lene_eq`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `ltgt_eq`: returns a computed value.
- `lteq_eq`: returns a computed value.
- `ltne_eq`: returns a computed value.
- `lege_eq`: returns a computed value.
- `leeq_eq`: returns a computed value.
- `lene_eq`: returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-optimized -fdump-tree-original`.
- Named GCC tree dump dependencies: `optimized`, `original`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized`, `original`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/107881`.
- Optimization/build flags of note: `-O2 -fdump-tree-optimized -fdump-tree-original`.
- Final assertions:
- `tree dump text check "a_\[0-9\]+.D. == b_\[0-9\]+.D.|b_\[0-9\]+.D. == a_\[0-9\]+.D." "optimized"`
- `tree dump text check "x_\[0-9\]+.D. > y_\[0-9\]+.D.|y_\[0-9\]+.D. < x_\[0-9\]+.D." "optimized"`
- `tree dump text check "z_\[0-9\]+.D. <= w_\[0-9\]+.D.|w_\[0-9\]+.D. >= y_\[0-9\]+.D." "optimized"`
- `tree dump text check "i_\[0-9\]+.D. == j_\[0-9\]+.D.|j_\[0-9\]+.D. == i_\[0-9\]+.D." "optimized"`
- `tree dump text check "k_\[0-9\]+.D. >= l_\[0-9\]+.D.|l_\[0-9\]+.D. <= k_\[0-9\]+.D." "optimized"`
- `tree dump text check "m_\[0-9\]+.D. < n_\[0-9\]+.D.|n_\[0-9\]+.D. > m_\[0-9\]+.D." "optimized"`
