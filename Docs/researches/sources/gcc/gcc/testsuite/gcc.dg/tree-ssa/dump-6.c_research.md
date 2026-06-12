# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/dump-6.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises tree-dump stability and pass visibility. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `f2`, `f4`, `f8`. It also preserves regression context via `PR middle-end/90676 - default GIMPLE dumps lack information`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `f2`, `f4`, `f8`.
- File-scope state used to anchor optimization effects: `a2`, `a4`, `a8`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `f2`: moves or mutates scalar/aggregate data to expose optimizer behavior.
- `f4`: moves or mutates scalar/aggregate data to expose optimizer behavior.
- `f8`: iterates with explicit loops; moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It relies on the optimizer pipeline without pinning the result to a named tree-dump pass.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR middle-end/90676 - default GIMPLE dumps lack information`.
- Final assertions:
- No `dg-final` directive appears; the file relies on the configured harness mode itself as the pass/fail signal.
