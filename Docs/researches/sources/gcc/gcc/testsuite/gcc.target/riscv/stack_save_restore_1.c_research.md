# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/stack_save_restore_1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack_save_restore_1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down stack save/restore helpers and whether frame state survives nested calls. The main callable surface is bar. Scenario-shaping options include -march=rv64imafc -mabi=lp64f -msave-restore -O2 -fno-schedule-insns -fno-schedule-insns2 -fno-unroll-loops -fno-peel-loops.

## Important APIs/data structures
- Function definitions in the file: bar.
- RISC-V intrinsic entry points used directly: __riscv_save_, __riscv_restore_.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `for` loop(s), 1 `return` site(s).
- Named entry points participating directly are bar.
- Final validation is deferred to directives such as **, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64imafc -mabi=lp64f -msave-restore -O2 -fno-schedule-insns -fno-schedule-insns2 -fno-unroll-loops -fno-peel-loops.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-flto".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially **, which couples the testcase to exact backend lowering details.
- RISC-V intrinsics like __riscv_save_, __riscv_restore_ bind the source directly to the frontend headers and the backend intrinsic expander.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -march=rv64imafc -mabi=lp64f -msave-restore -O2 -fno-schedule-insns -fno-schedule-insns2 -fno-unroll-loops -fno-peel-loops, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for **.
- Reproduction depends on the in-file option set -march=rv64imafc -mabi=lp64f -msave-restore -O2 -fno-schedule-insns -fno-schedule-insns2 -fno-unroll-loops -fno-peel-loops.
