# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/types-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `types-2.c` under `sources/gcc/gcc/testsuite/gcc.target/ia64`. The harness runs it as a `run target ia64*-hp-hpux*` case through DejaGnu, and the file-local directives define the pass/fail condition. It checks that IA-64 HP-UX builtin scalar and floating types remain distinct where required, using redeclaration conflicts instead of runtime code. The visible callable surface is main.

## Important APIs/data structures
- Function definitions in the file: main.
- Target-specific builtin or intrinsic entry points: __alignof__.

## Control flow
- Execution flows through `main` or another runtime entry point, sets up representative inputs, and uses abort-style assertions to turn semantic mismatches into test failures.
- Observable flow-shaping constructs in the raw source include 4 `if` condition(s), 5 `return` site(s).
- Named function entry points participating directly in this flow are main.

## Dependencies
- DejaGnu action and target gating come from `dg-do run target ia64*-hp-hpux*` with effective-target requirements none.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Source calls to __alignof__ integrate front-end declarations with target-specific builtin expansion in the backend.
- The IA-64 files depend on HP-UX-specific target hooks, which means they are only meaningful when the backend exposes those attribute and type extensions.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed edge cases, not the full numeric or ABI surface of the targeted instructions.
- IA-64 HP-UX coverage is target-specific and likely low-frequency in CI, which raises the risk of latent breakage surviving until a niche configuration runs the testcase.

## Test/build signals
- Primary harness mode: `dg-do run target ia64*-hp-hpux*`.
- The main success signal is successful compilation or execution under the requested target/options, with little extra post-processing in the harness.
