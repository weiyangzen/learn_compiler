# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/save-restore-5.c

## Purpose
This file is a GCC testsuite compile-only testcase named `save-restore-5.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down RISC-V `-msave-restore` prologue and epilogue expansion, including callee-saved register preservation across calls and tail-call edges. The main callable surface is func.

## Important APIs/data structures
- Function definitions in the file: func.
- Important data structures and aliases: typedefs void.
- File-scope objects or declarations: a.

## Control flow
- Save/restore tests enter one small function, perturb callee-saved state or CFA bookkeeping, then call out so prologue and epilogue synthesis dominate the result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly are func.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.

## Risks
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
