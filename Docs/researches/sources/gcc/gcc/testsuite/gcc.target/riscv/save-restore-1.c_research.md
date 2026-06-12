# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/save-restore-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `save-restore-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `run` case, and the embedded directives define the observable backend contract. It exists to lock down RISC-V `-msave-restore` prologue and epilogue expansion, including callee-saved register preservation across calls and tail-call edges. The main callable surface is g, f, main. Scenario-shaping options include -msave-restore -fomit-frame-pointer.

## Important APIs/data structures
- Function definitions in the file: g, f, main.
- GCC attributes participating in semantics: noinline.
- Included headers that provide the effective API: <stdlib.h>.

## Control flow
- Save/restore tests enter one small function, perturb callee-saved state or CFA bookkeeping, then call out so prologue and epilogue synthesis dominate the result.
- Raw source flow-shaping constructs include 1 `if` condition(s), 2 `return` site(s).
- Named entry points participating directly are g, f, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements none.
- In-source compiler-option dependencies: -msave-restore -fomit-frame-pointer.
- Source-level include dependencies: <stdlib.h>.
- Attribute parsing depends on GCC honoring: noinline.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Attribute handling through noinline is part of the observable contract.

## Risks
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -msave-restore -fomit-frame-pointer, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is run, which is the primary build or execution signal for this file.
- Reproduction depends on the in-file option set -msave-restore -fomit-frame-pointer.
