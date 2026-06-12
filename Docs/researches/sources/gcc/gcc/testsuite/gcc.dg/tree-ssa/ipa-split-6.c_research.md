# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ipa-split-6.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises IPA function splitting. It also preserves regression context via `PR tree-optimization/52019`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- No ordinary top-level function body is directly spelled out after macro stripping; the practical test surface comes from the directive block and any macro expansion.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- Control flow is mostly generated or incidental; the important flow is GCC parsing the file, running the requested optimization pipeline, then exposing dump text for the harness.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O3 -fno-tree-sra -fdump-tree-fnsplit -fdump-tree-optimized --param=builtin-expect-probability=100`.
- Header dependencies: `ipa-split-5.c`.
- Named GCC tree dump dependencies: `fnsplit`, `optimized`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `fnsplit`, `optimized`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.

## Test/Build Signals
- Primary harness mode: `compile`.
- Regression marker(s): `PR tree-optimization/52019`.
- Optimization/build flags of note: `-O3 -fno-tree-sra -fdump-tree-fnsplit -fdump-tree-optimized --param=builtin-expect-probability=100`.
- Final assertions:
- `tree dump count check "Splitting function" 1 "fnsplit"`
- `tree dump text check "part" "optimized"`
