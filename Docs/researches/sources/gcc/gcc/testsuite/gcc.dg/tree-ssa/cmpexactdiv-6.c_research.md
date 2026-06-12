# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmpexactdiv-6.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises comparison canonicalization for exact-division style arithmetic. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `f1`, `f2`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `f1`, `f2`.
- Declared types or aggregate carriers: `intptr_t`.
- GCC builtins referenced directly: `__builtin_unreachable`, `__builtin_assume_aligned`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `f1`: branches on conditional tests; calls `__builtin_unreachable`; uses GCC builtins directly; returns a computed value.
- `f2`: calls `__builtin_assume_aligned`; uses GCC builtins directly; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-optimized-raw`.
- Named GCC tree dump dependencies: `optimized-raw`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized-raw`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-tree-optimized-raw`.
- Final assertions:
- No `dg-final` directive appears; the file relies on the configured harness mode itself as the pass/fail signal.
