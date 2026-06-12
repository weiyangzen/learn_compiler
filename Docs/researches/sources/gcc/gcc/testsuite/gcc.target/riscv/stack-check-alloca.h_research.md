# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/stack-check-alloca.h

## Purpose
This file is a GCC testsuite header fixture named `stack-check-alloca.h` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. It exists to be included by sibling tests rather than to build as an independent testcase. It exists to lock down stack-clash protection probing order, CFA updates, and frame growth sequences on RISC-V. The main callable surface is g, f_caller.

## Important APIs/data structures
- Function definitions in the file: g, f_caller.
- GCC builtins used directly: __builtin_alloca.
- Local macros shaping the test contract: alloca.
- GCC attributes participating in semantics: noinline, noipa.

## Control flow
- The header contributes a small reusable harness body; includers supply the concrete types, data tables, and helper macros that turn it into a runnable test.
- Named entry points participating directly are g, f_caller.

## Dependencies
- This helper header has no standalone harness action; target gating and execution mode are inherited from the including tests.
- Local macro definitions that shape the testcase: alloca.
- Attribute parsing depends on GCC honoring: noinline, noipa.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Attribute handling through noinline, noipa is part of the observable contract.

## Risks
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
