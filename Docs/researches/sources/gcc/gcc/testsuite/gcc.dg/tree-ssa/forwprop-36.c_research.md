# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/forwprop-36.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises tree forward propagation. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`, `main`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `foo`, `main`.
- Declared types or aggregate carriers: `u128`.
- File-scope state used to anchor optimization effects: `b`.
- GCC builtins referenced directly: `__builtin_abort`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: returns a computed value.
- `main`: branches on conditional tests; calls `foo`, `__builtin_abort`; uses GCC builtins directly; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O -fdump-tree-cddce1`.
- Named GCC tree dump dependencies: `cddce1`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `cddce1`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O -fdump-tree-cddce1`.
- Final assertions:
- `tree dump text check "if \\(b\\.\[01\]_\[0-9\]+ != 0\\)" "cddce1"`
