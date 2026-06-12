# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/complex-7.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises complex arithmetic lowering and optimization. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `f`, `g`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `f`, `g`.
- GCC builtins referenced directly: `__builtin_cimagf`, `__builtin_cexpi`, `__builtin_creal`, `__builtin_cos`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `f`: calls `__builtin_cimagf`; uses GCC builtins directly; returns a computed value.
- `g`: calls `__builtin_cexpi`, `__builtin_creal`; uses GCC builtins directly; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O -fdump-tree-forwprop1`.
- Named GCC tree dump dependencies: `forwprop1`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `forwprop1`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O -fdump-tree-forwprop1`.
- Final assertions:
- `tree dump text check "__builtin_cos" "forwprop1"`
- `tree dump count check "IMAGPART_EXPR" 2 "forwprop1"`
