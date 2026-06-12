# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/forwprop-39.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises tree forward propagation. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `foo`.
- GCC builtins referenced directly: `__builtin_complex`.
- External declarations supplied by the harness/runtime: `push1`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: calls `push1`, `__builtin_complex`; uses GCC builtins directly.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-forwprop1 -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `forwprop1`, `optimized`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `forwprop1`, `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-forwprop1 -fdump-tree-optimized`.
- Final assertions:
- `tree dump absence check "COMPLEX_EXPR" "forwprop1"`
- `tree dump absence check "REALPART_EXPR" "optimized"`
