# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/save-restore-3.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `save-restore-3.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down RISC-V `-msave-restore` prologue and epilogue expansion, including callee-saved register preservation across calls and tail-call edges. The main callable surface is bar. Scenario-shaping options include -msave-restore.

## Important APIs/data structures
- Function definitions in the file: bar.

## Control flow
- Save/restore tests enter one small function, perturb callee-saved state or CFA bookkeeping, then call out so prologue and epilogue synthesis dominate the result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly are bar.
- Final validation is deferred to directives such as call\[ \t\]*t0,__riscv_save_0, tail\[ \t\]*__riscv_restore_0, tail\[ \t\]*foo, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -msave-restore.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-O1" "-Og".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially call\[ \t\]*t0,__riscv_save_0, tail\[ \t\]*__riscv_restore_0, tail\[ \t\]*foo, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -msave-restore, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for call\[ \t\]*t0,__riscv_save_0, tail\[ \t\]*__riscv_restore_0, tail\[ \t\]*foo.
- Reproduction depends on the in-file option set -msave-restore.
