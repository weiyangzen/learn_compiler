# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ldist-strlen-2.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises loop distribution and memory partitioning. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `test_pos`, `test_neg`, `test_including_null_char`, `main`. The expected result is expressed through both runtime behavior and DejaGnu dump/assembler scans.

## Important APIs/Data Structures
- Functions under test: `test_pos`, `test_neg`, `test_including_null_char`, `main`.
- Declared types or aggregate carriers: `size_t`.
- External declarations supplied by the harness/runtime: `malloc`, `memset`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `test_pos`: iterates with explicit loops; returns a computed value.
- `test_neg`: iterates with explicit loops; returns a computed value.
- `test_including_null_char`: iterates with explicit loops; returns a computed value.
- `main`: calls `malloc`, `assert`, `memset`, `test_pos`, `test_neg`; returns a computed value; moves or mutates scalar/aggregate data to expose optimizer behavior.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `run`.
- Compiler options under test: `-O2 -ftree-loop-distribution -fdump-tree-ldist-details`.
- Header dependencies: `assert.h`.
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
- Optimization/build flags of note: `-O2 -ftree-loop-distribution -fdump-tree-ldist-details`.
- Final assertions:
- `tree dump count check "generated strlenQI\n" 3 "ldist"`
