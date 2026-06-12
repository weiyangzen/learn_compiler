# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/fclass-run.c

## Purpose
This file is a GCC testsuite runtime testcase named `fclass-run.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `run` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is main, test_fclass_f, test_fclass_d. Scenario-shaping compiler options include -O2 -fsignaling-nans -D_GNU_SOURCE -std=c23.

## Important APIs/data structures
- Function definitions in the file: main.
- Target-specific builtin or intrinsic entry points: __builtin_abort, __builtin_inff, __builtin_nanf, __builtin_nansf, __builtin_inf, __builtin_nan, __builtin_nans.

## Control flow
- Execution flows through `main` or another runtime entry point, sets up representative inputs, and uses abort-style assertions to turn semantic mismatches into test failures.
- Named function entry points participating directly in this flow are main, test_fclass_f, test_fclass_d.

## Dependencies
- DejaGnu action and target gating come from `dg-do run` with effective-target requirements fenv_exceptions.
- Compiler-option dependencies encoded in-source: -O2 -fsignaling-nans -D_GNU_SOURCE -std=c23.
- Source-level include dependencies: <fenv.h>, "fclass-compile.c".
- Local macro definitions that shape the testcase: ASSERT_EQ.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Source calls to __builtin_abort, __builtin_inff, __builtin_nanf, __builtin_nansf, __builtin_inf, __builtin_nan, __builtin_nans integrate front-end declarations with target-specific builtin expansion in the backend.
- The runtime test directly reuses helper definitions from `fclass-compile.c`, making the compile-time instruction-selection helper part of the executable test path.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed edge cases, not the full numeric or ABI surface of the targeted instructions.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O2 -fsignaling-nans -D_GNU_SOURCE -std=c23.
- Effective-target gating: fenv_exceptions.
- The main success signal is successful compilation or execution under the requested target/options, with little extra post-processing in the harness.
