# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sfb.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `sfb.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down comparison synthesis for signed floating-branch style conditions on RISC-V. The main callable surface is f1, f2, f3, f4. Scenario-shaping options include -O2 -march=rv32gc -mabi=ilp32d -mtune=sifive-7-series.

## Important APIs/data structures
- Function definitions in the file: f1, f2, f3, f4.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Named entry points participating directly are f1, f2, f3, f4.
- Final validation is deferred to directives such as bne, movcc, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=rv32gc -mabi=ilp32d -mtune=sifive-7-series.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially bne, movcc, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -O2 -march=rv32gc -mabi=ilp32d -mtune=sifive-7-series, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for bne, movcc.
- Reproduction depends on the in-file option set -O2 -march=rv32gc -mabi=ilp32d -mtune=sifive-7-series.
