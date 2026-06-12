# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/forwprop-20.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises tree forward propagation. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `f`, `g`, `h`, `i`, `j`, `k`, `l`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `f`, `g`, `h`, `i`, `j`, `k`, `l`.
- GCC builtins referenced directly: `__builtin_shuffle`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `f`: calls `__builtin_shuffle`; uses GCC builtins directly; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `g`: calls `__builtin_shuffle`; uses GCC builtins directly; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `h`: calls `__builtin_shuffle`; uses GCC builtins directly; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `i`: calls `__builtin_shuffle`; uses GCC builtins directly; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `j`: calls `__builtin_shuffle`; uses GCC builtins directly; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `k`: calls `__builtin_shuffle`; uses GCC builtins directly; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `l`: calls `__builtin_shuffle`; uses GCC builtins directly; moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O -fdump-tree-forwprop1`.
- Header dependencies: `stdint.h`.
- Named GCC tree dump dependencies: `forwprop1`.
- Effective-target requirements: `double64`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `forwprop1`.
- The test only participates when the target satisfies: `double64`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O -fdump-tree-forwprop1`.
- Final assertions:
- `tree dump absence check "VEC_PERM_EXPR" "forwprop1"`
