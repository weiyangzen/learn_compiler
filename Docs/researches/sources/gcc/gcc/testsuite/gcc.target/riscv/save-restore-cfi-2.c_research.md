# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/save-restore-cfi-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `save-restore-cfi-2.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down RISC-V `-msave-restore` prologue and epilogue expansion, including callee-saved register preservation across calls and tail-call edges. The main callable surface is foo. Scenario-shaping options include -fdump-rtl-pro_and_epilogue -O2 -march=rv64gc -mabi=lp64d -msave-restore -mcmodel=medany.

## Important APIs/data structures
- Function definitions in the file: foo.

## Control flow
- Save/restore tests enter one small function, perturb callee-saved state or CFA bookkeeping, then call out so prologue and epilogue synthesis dominate the result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly are foo.
- Final validation is deferred to directives such as expr_list:REG_CFA_OFFSET \(set \(mem/c:DI, expr_list:REG_CFA_RESTORE \(reg:DI 8 s0\), so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -fdump-rtl-pro_and_epilogue -O2 -march=rv64gc -mabi=lp64d -msave-restore -mcmodel=medany.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-Os" "-O1" "-O0" "-Og" "-O3" "-Oz" "-flto".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially expr_list:REG_CFA_OFFSET \(set \(mem/c:DI, expr_list:REG_CFA_RESTORE \(reg:DI 8 s0\), which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -fdump-rtl-pro_and_epilogue -O2 -march=rv64gc -mabi=lp64d -msave-restore -mcmodel=medany, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for expr_list:REG_CFA_OFFSET \(set \(mem/c:DI, expr_list:REG_CFA_RESTORE \(reg:DI 8 s0\).
- Reproduction depends on the in-file option set -fdump-rtl-pro_and_epilogue -O2 -march=rv64gc -mabi=lp64d -msave-restore -mcmodel=medany.
