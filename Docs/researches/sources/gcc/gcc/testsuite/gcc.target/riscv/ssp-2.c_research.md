# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/ssp-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `ssp-2.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile target riscv64*-*-*` case, and the embedded directives define the observable backend contract. It exists to lock down stack-smashing protection prologues and epilogues, including their interaction with RISC-V compressed push/pop sequences. The main callable surface is __attribute__. Scenario-shaping options include -O0 -march=rv64gc_zicfiss -mabi=lp64d -fcf-protection=return.

## Important APIs/data structures
- Function definitions in the file: __attribute__.
- GCC attributes participating in semantics: interrupt.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Named entry points participating directly are __attribute__.
- Final validation is deferred to directives such as sd\tra, ld\tra, sspopchk\tra, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target riscv64*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O0 -march=rv64gc_zicfiss -mabi=lp64d -fcf-protection=return.
- Attribute parsing depends on GCC honoring: interrupt.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially sd\tra, ld\tra, sspopchk\tra, which couples the testcase to exact backend lowering details.
- Attribute handling through interrupt is part of the observable contract.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -O0 -march=rv64gc_zicfiss -mabi=lp64d -fcf-protection=return, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile target riscv64*-*-*, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for sd\tra, ld\tra, sspopchk\tra.
- Reproduction depends on the in-file option set -O0 -march=rv64gc_zicfiss -mabi=lp64d -fcf-protection=return.
