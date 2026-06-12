# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/eh_return-normal-return.c

## Purpose
This file is a GCC testsuite runtime testcase named `eh_return-normal-return.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch`. The harness runs it as a `run` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is foo, main, abort. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- Function definitions in the file: foo, main.
- Target-specific builtin or intrinsic entry points: __builtin_eh_return, __builtin_return_address.
- GCC attributes used as part of the contract: noinline.

## Control flow
- Execution flows through `main` or another runtime entry point, sets up representative inputs, and uses abort-style assertions to turn semantic mismatches into test failures.
- Observable flow-shaping constructs in the raw source include 3 `if` condition(s), 3 `return` site(s).
- Named function entry points participating directly in this flow are foo, main, abort.

## Dependencies
- DejaGnu action and target gating come from `dg-do run` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2.
- Source-level include dependencies: <stdlib.h>.
- Attribute parsing or semantics depend on GCC understanding: noinline.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Source calls to __builtin_eh_return, __builtin_return_address integrate front-end declarations with target-specific builtin expansion in the backend.
- GCC attribute or pragma processing is part of the contract via noinline, so both parser and target-option plumbing are exercised.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed edge cases, not the full numeric or ABI surface of the targeted instructions.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O2.
- The main success signal is successful compilation or execution under the requested target/options, with little extra post-processing in the harness.
