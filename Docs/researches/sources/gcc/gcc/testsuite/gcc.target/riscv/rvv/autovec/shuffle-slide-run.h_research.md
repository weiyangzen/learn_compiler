# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/shuffle-slide-run.h

## Purpose
This file is a GCC testsuite header fixture named `shuffle-slide-run.h` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec`. It is meant to be included by sibling tests rather than executed standalone. It exists to lock down shared shuffle slide runtime verification. The visible callable surface in the file is DO_ALL_TEST8.

## Important APIs/data structures
- Function definitions in the file: DO_ALL_TEST8.
- Preprocessor-generated API surface: comp(res_##TYPE, ref_##TYPE, NUNITS).
- Local macro definitions shaping the testcase: comp, CHECK4, CHECK8, CHECK16, CHECK32, CHECK64, CHECK128, CALL_CHECK4, CALL_CHECK8, CALL_CHECK16, CALL_CHECK32, CALL_CHECK64, and 1 more.
- GCC attributes participating in semantics or optimization: noipa.
- Builtins used for control or failure signaling: __builtin_abort.

## Control flow
- The header contributes shared runtime scaffolding; includers supply the concrete types, data symbols, and harness mode.
- Raw source flow-shaping constructs include 1 `for` loop(s), 1 `if` condition(s).
- Named entry points participating directly in this flow are DO_ALL_TEST8.

## Dependencies
- This helper header has no standalone harness action; target gating and execution requirements are inherited from includers.
- Local macro definitions that shape the testcase: comp, CHECK4, CHECK8, CHECK16, CHECK32, CHECK64, CHECK128, CALL_CHECK4, CALL_CHECK8, CALL_CHECK16, CALL_CHECK32, CALL_CHECK64, CALL_CHECK128.
- Attribute parsing or optimization decisions depend on GCC honoring: noipa.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Builtins like __builtin_abort connect the runtime harness to hard failure reporting.
- Attribute handling is part of the contract through noipa.
- As a shared header, its integration surface is primarily textual inclusion into many sibling test wrappers.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI or data-dependent bugs can stay invisible if the emitted pattern still matches.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested RVV options, with little extra post-processing.
