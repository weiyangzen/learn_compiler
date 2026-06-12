# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/counts-1.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises profile/count metadata preservation through optimization. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `i_am_also_unlikely`, `i_am_also_unlikely2`, `i_am_not_unlikely`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `i_am_also_unlikely`, `i_am_also_unlikely2`, `i_am_not_unlikely`.
- GCC builtins referenced directly: `__builtin_exit`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `i_am_also_unlikely`: branches on conditional tests; calls `unlikely`, `unlikely2`.
- `i_am_also_unlikely2`: branches on conditional tests; calls `i_am_also_unlikely`, `unlikely`.
- `i_am_not_unlikely`: branches on conditional tests; calls `__builtin_exit`, `i_am_also_unlikely2`; uses GCC builtins directly.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `optimized`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-optimized`.
- Final assertions:
- `tree dump text check "i_am_also_unlikely\[^\r\n\]*(unlikely executed)" "optimized"`
- `tree dump text check "i_am_also_unlikely2\[^\r\n\]*(unlikely executed)" "optimized"`
- `tree dump absence check "i_am_not_unlikely\[^\r\n\]*(unlikely executed)" "optimized"`
