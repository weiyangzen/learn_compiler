# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ipa-split-5.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises IPA function splitting. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `split_me`, `test`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `split_me`, `test`.
- Declared types or aggregate carriers: `a`.
- File-scope state used to anchor optimization effects: `val`.
- GCC builtins referenced directly: `__builtin_expect`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `split_me`: branches on conditional tests; calls `__builtin_expect`, `make_me_big`; uses GCC builtins directly; returns a computed value.
- `test`: calls `split_me`.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O3 -fdump-tree-fnsplit -fdump-tree-optimized --param=builtin-expect-probability=100`.
- Named GCC tree dump dependencies: `fnsplit`, `optimized`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `fnsplit`, `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O3 -fdump-tree-fnsplit -fdump-tree-optimized --param=builtin-expect-probability=100`.
- Final assertions:
- `tree dump count check "Splitting function" 1 "fnsplit"`
- `tree dump text check "part" "optimized"`
