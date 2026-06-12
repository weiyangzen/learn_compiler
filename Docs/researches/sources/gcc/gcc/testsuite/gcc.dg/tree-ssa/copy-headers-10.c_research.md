# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/copy-headers-10.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises loop/header copying and CFG reshaping. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `size`, `f`. It also preserves regression context via `PR tree-optimization/122734`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `size`, `f`.
- GCC builtins referenced directly: `__builtin_unreachable`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `size`: branches on conditional tests; calls `__builtin_unreachable`; uses GCC builtins directly; returns a computed value.
- `f`: iterates with explicit loops; calls `size`; moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O3 -fdump-tree-ch-details -fdump-tree-ldist-details`.
- Named GCC tree dump dependencies: `ch-details`, `ldist-details`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `ch-details`, `ldist-details`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/122734`.
- Optimization/build flags of note: `-O3 -fdump-tree-ch-details -fdump-tree-ldist-details`.
- Final assertions:
- `tree dump count check "Duplicating bb . is a win" 1 "ch2"`
- `tree dump count check "Will duplicate bb" 2 "ch2"`
- `tree dump text check "is now do-while loop" "ch2"`
- `tree dump text check "generated memset zero" "ldist"`
