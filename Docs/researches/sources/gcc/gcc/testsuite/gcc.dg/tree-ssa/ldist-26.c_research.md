# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ldist-26.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises loop distribution and memory partitioning. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`, `main`. The expected result is expressed through both runtime behavior and DejaGnu dump/assembler scans.

## Important APIs/Data Structures
- Functions under test: `foo`, `main`.
- File-scope state used to anchor optimization effects: `c`.
- External declarations supplied by the harness/runtime: `abort`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: branches on conditional tests; iterates with explicit loops; returns a computed value; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `main`: branches on conditional tests; iterates with explicit loops; calls `foo`, `abort`; returns a computed value; moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `run`.
- Compiler options under test: `-O3 -ftree-loop-distribution -fdump-tree-ldist-details`.
- Named GCC tree dump dependencies: `ldist-details`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `run` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `ldist-details`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.
- Runtime-mode failures can reflect either a semantic miscompile or a mismatch between execution behavior and the secondary scan expectations.

## Test/Build Signals
- Primary harness mode: `run`.
- Optimization/build flags of note: `-O3 -ftree-loop-distribution -fdump-tree-ldist-details`.
- Final assertions:
- `tree dump count check "distributed: split to 1 loops and 1 library calls" 2 "ldist"`
- `tree dump count check "generated memset zero" 2 "ldist"`
