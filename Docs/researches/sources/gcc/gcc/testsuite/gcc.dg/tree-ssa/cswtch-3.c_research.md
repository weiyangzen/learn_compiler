# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cswtch-3.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises switch conversion and switch lowering heuristics. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`, `f1`, `f2`, `f3`, `f4`, `f5`, `main`. It also preserves regression context via `PR tree-optimization/79472`. The expected result is expressed through both runtime behavior and DejaGnu dump/assembler scans.

## Important APIs/Data Structures
- Functions under test: `foo`, `f1`, `f2`, `f3`, `f4`, `f5`, `main`.
- File-scope state used to anchor optimization effects: `expected`.
- Macros shaping the test surface: `T`.
- GCC builtins referenced directly: `__builtin_abort`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: branches on conditional tests; calls `__builtin_abort`; uses GCC builtins directly.
- `f1`: branches on conditional tests; dispatches through a switch; calls `__builtin_abort`, `foo`; uses GCC builtins directly.
- `f2`: dispatches through a switch; calls `foo`.
- `f3`: dispatches through a switch; calls `foo`.
- `f4`: branches on conditional tests; dispatches through a switch; calls `foo`.
- `f5`: branches on conditional tests; dispatches through a switch; calls `foo`.
- `main`: calls `T`, `f1`, `f2`, `f3`, `f4`.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `run`.
- Compiler options under test: `-O2 -fdump-tree-switchconv`.
- Named GCC tree dump dependencies: `switchconv`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `run` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `switchconv`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.
- Runtime-mode failures can reflect either a semantic miscompile or a mismatch between execution behavior and the secondary scan expectations.

## Test/Build Signals
- Primary harness mode: `run`.
- Regression marker(s): `PR tree-optimization/79472`.
- Optimization/build flags of note: `-O2 -fdump-tree-switchconv`.
- Final assertions:
- `tree dump count check "Switch converted" 5 "switchconv"`
- `tree dump count check "= CSWTCH" 8 "switchconv"`
