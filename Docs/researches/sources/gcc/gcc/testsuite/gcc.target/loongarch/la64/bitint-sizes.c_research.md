# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/bitint-sizes.c

## Purpose
This file is a GCC testsuite compile-only testcase named `bitint-sizes.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `run target bitint` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is calc_size, main. Scenario-shaping compiler options include -std=c23.

## Important APIs/data structures
- Function definitions in the file: calc_size, main.
- Preprocessor-driven API surface: CHECK_SIZE(2), CHECK_SIZE(3), CHECK_SIZE(7), CHECK_SIZE(8), CHECK_SIZE(9), CHECK_SIZE(13), CHECK_SIZE(15), CHECK_SIZE(16), CHECK_SIZE(17), CHECK_SIZE(24), and 23 more.
- Target-specific builtin or intrinsic entry points: __builtin_abort.

## Control flow
- Execution flows through `main` or another runtime entry point, sets up representative inputs, and uses abort-style assertions to turn semantic mismatches into test failures.
- Observable flow-shaping constructs in the raw source include 6 `if` condition(s), 6 `return` site(s).
- Named function entry points participating directly in this flow are calc_size, main.

## Dependencies
- DejaGnu action and target gating come from `dg-do run target bitint` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -std=c23.
- Local macro definitions that shape the testcase: CHECK_SIZE.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Source calls to __builtin_abort integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed edge cases, not the full numeric or ABI surface of the targeted instructions.

## Test/build signals
- Primary harness mode: `dg-do run target bitint`.
- In-source build options: -std=c23.
- The main success signal is successful compilation or execution under the requested target/options, with little extra post-processing in the harness.
