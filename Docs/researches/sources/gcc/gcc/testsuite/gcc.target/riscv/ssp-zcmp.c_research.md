# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/ssp-zcmp.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `ssp-zcmp.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down stack-smashing protection prologues and epilogues, including their interaction with RISC-V compressed push/pop sequences. The main callable surface is printSomething, sibcaller. Scenario-shaping options include -Os -march=rv32g_zcmp_zcmop_zicfiss -mabi=ilp32d -fcf-protection=return.

## Important APIs/data structures
- Function definitions in the file: printSomething, sibcaller.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `for` loop(s), 2 `return` site(s).
- Named entry points participating directly are printSomething, sibcaller.
- Final validation is deferred to directives such as cm\.popret, **, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -Os -march=rv32g_zcmp_zcmop_zicfiss -mabi=ilp32d -fcf-protection=return.
- Conditional skip or expected-failure filters: dg-skip-if "needs -Os" *-*-* "-O0" "-O1" "-O2" "-O3" "-Og" "-Oz" "".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially cm\.popret, **, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -Os -march=rv32g_zcmp_zcmop_zicfiss -mabi=ilp32d -fcf-protection=return, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for cm\.popret, **.
- Reproduction depends on the in-file option set -Os -march=rv32g_zcmp_zcmop_zicfiss -mabi=ilp32d -fcf-protection=return.
