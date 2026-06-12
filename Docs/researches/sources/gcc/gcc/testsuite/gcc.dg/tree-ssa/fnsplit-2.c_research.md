# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/fnsplit-2.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises function splitting or hot/cold partitioning. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `split_me`, `main`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `split_me`, `main`.
- File-scope state used to anchor optimization effects: `b`.
- GCC builtins referenced directly: `__builtin_expect`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `split_me`: branches on conditional tests; iterates with explicit loops; calls `__builtin_expect`, `test`, `q`; uses GCC builtins directly.
- `main`: iterates with explicit loops; calls `split_me`; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-fnsplit-blocks-details`.
- Named GCC tree dump dependencies: `fnsplit-blocks-details`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `fnsplit-blocks-details`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-fnsplit-blocks-details`.
- Final assertions:
- `tree dump count check "Splitting function at:" 1 "fnsplit"`
- `tree dump count check "Invalid sum" 0 "fnsplit"`
