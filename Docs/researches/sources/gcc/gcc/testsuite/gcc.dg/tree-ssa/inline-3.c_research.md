# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/inline-3.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises IPA or tree inlining behavior. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `inline_me`, `main`, `inline_through_me`, `inline_me_too`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `inline_me`, `main`, `inline_through_me`, `inline_me_too`.
- External declarations supplied by the harness/runtime: `inlined`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `inline_me`: calls `inlined`.
- `main`: calls `inline_through_me`.
- `inline_through_me`: calls `ptr`.
- `inline_me_too`: calls `inlined`.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-einline-optimized --param max-early-inliner-iterations=2`.
- Named GCC tree dump dependencies: `einline-optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `einline-optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-einline-optimized --param max-early-inliner-iterations=2`.
- Final assertions:
- `tree dump count check "Inlining inline_me/\[0-9\]* " 1 "einline"`
- `tree dump count check "Inlining inline_me_too/\[0-9\]* " 1 "einline"`
