# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ipa-split-3.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises IPA function splitting. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`, `bar`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `foo`, `bar`.
- File-scope state used to anchor optimization effects: `c`.
- GCC builtins referenced directly: `__builtin_expect`, `__builtin_printf`, `__builtin_abort`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: branches on conditional tests; calls `__builtin_expect`, `__builtin_printf`, `__builtin_abort`; uses GCC builtins directly; returns a computed value.
- `bar`: calls `foo`; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It relies on the optimizer pipeline without pinning the result to a named tree-dump pass.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.

## Test/Build Signals
- Primary harness mode: `compile`.
- Final assertions:
- No `dg-final` directive appears; the file relies on the configured harness mode itself as the pass/fail signal.
