# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cswtch-4.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises switch conversion and switch lowering heuristics. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `frobulate`, `frobulate_for_gcc`. It also preserves regression context via `PR tree-optimization/79472`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `frobulate`, `frobulate_for_gcc`.
- GCC builtins referenced directly: `__builtin_abort`, `__builtin_printf`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `frobulate`: dispatches through a switch; calls `__builtin_abort`, `__builtin_printf`; uses GCC builtins directly.
- `frobulate_for_gcc`: branches on conditional tests; dispatches through a switch; calls `__builtin_abort`, `__builtin_printf`; uses GCC builtins directly.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-tree-switchconv`.
- Named GCC tree dump dependencies: `switchconv`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `switchconv`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/79472`.
- Optimization/build flags of note: `-O2 -fdump-tree-switchconv`.
- Final assertions:
- `tree dump count check "Switch converted" 2 "switchconv"`
- `tree dump count check "= CSWTCH" 2 "switchconv"`
