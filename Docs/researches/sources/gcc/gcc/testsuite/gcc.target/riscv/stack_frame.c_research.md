# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/stack_frame.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack_frame.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down frame layout under mixed scalar and floating-point pressure, with a scan that rejects out-of-frame stack offsets. The main callable surface is foo. Scenario-shaping options include -O2 -march=rv32imafc -mabi=ilp32f.

## Important APIs/data structures
- Function definitions in the file: foo.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `for` loop(s), 1 `return` site(s).
- Named entry points participating directly are foo.
- Final validation is deferred to directives such as ,-[0-9]+\(sp\), so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=rv32imafc -mabi=ilp32f.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially ,-[0-9]+\(sp\), which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -O2 -march=rv32imafc -mabi=ilp32f, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for ,-[0-9]+\(sp\).
- Reproduction depends on the in-file option set -O2 -march=rv32imafc -mabi=ilp32f.
