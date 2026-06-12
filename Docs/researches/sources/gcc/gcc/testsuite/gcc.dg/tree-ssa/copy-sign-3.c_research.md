# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/copy-sign-3.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises copysign-style folding and builtin handling. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`, `bar`, `baz`. It also preserves regression context via `PR tree-optimization/96715`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `foo`, `bar`, `baz`.
- GCC builtins referenced directly: `__builtin_copysign`, `__builtin_copysignf`, `__builtin_copysignl`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: calls `__builtin_copysignf`; uses GCC builtins directly; returns a computed value.
- `bar`: calls `__builtin_copysign`; uses GCC builtins directly; returns a computed value.
- `baz`: calls `__builtin_copysignl`; uses GCC builtins directly; returns a computed value.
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

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/96715`.
- Optimization/build flags of note: `-O2 -fdump-tree-optimized`.
- Final assertions:
- `tree dump absence check "= __builtin_copysign" "optimized"`
- `tree dump count check " = -x_\[0-9]*\\(D\\)" 3 "optimized"`
