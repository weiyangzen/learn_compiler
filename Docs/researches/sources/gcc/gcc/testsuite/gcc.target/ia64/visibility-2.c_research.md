# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/visibility-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `visibility-2.c` under `sources/gcc/gcc/testsuite/gcc.target/ia64`. The harness runs it as a `link target ia64*-*-linux*` case through DejaGnu, and the file-local directives define the pass/fail condition. It verifies IA-64 HP-UX symbol visibility attributes by inspecting emitted metadata rather than executing code. The visible callable surface is foo, bar, main. Scenario-shaping compiler options include -O2 -fpic.

## Important APIs/data structures
- Function definitions in the file: bar, main.
- GCC attributes used as part of the contract: visibility ("hidden".

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Named function entry points participating directly in this flow are foo, bar, main.

## Dependencies
- DejaGnu action and target gating come from `dg-do link target ia64*-*-linux*` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -fpic.
- Attribute parsing or semantics depend on GCC understanding: visibility ("hidden".

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- GCC attribute or pragma processing is part of the contract via visibility ("hidden", so both parser and target-option plumbing are exercised.
- The IA-64 files depend on HP-UX-specific target hooks, which means they are only meaningful when the backend exposes those attribute and type extensions.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.
- IA-64 HP-UX coverage is target-specific and likely low-frequency in CI, which raises the risk of latent breakage surviving until a niche configuration runs the testcase.

## Test/build signals
- Primary harness mode: `dg-do link target ia64*-*-linux*`.
- In-source build options: -O2 -fpic.
- The main success signal is successful compilation or execution under the requested target/options, with little extra post-processing in the harness.
