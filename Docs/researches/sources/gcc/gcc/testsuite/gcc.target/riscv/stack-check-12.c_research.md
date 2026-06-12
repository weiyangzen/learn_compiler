# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/stack-check-12.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-check-12.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down stack-clash protection probing order, CFA updates, and frame growth sequences on RISC-V. The main callable surface is frob. Scenario-shaping options include -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables -fno-stack-protector --param stack-clash-protection-guard-size=16.

## Important APIs/data structures
- Function definitions in the file: frob.
- Important data structures and aliases: typedefs uint64_t.
- GCC attributes participating in semantics: mode, DI.

## Control flow
- Stack-check tests keep application logic trivial and force most observable behavior into function entry, probing loops, and the compiler-generated frame-growth sequence.
- Named entry points participating directly are frob.
- Final validation is deferred to directives such as li\\tt0,65536, sub\\tsp,sp,t0\\n\\tsd\\tzero,1024\\(sp\\), sd\\tzero,, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements supports_stack_clash_protection.
- In-source compiler-option dependencies: -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables -fno-stack-protector --param stack-clash-protection-guard-size=16.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-g".
- Attribute parsing depends on GCC honoring: mode, DI.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially li\\tt0,65536, sub\\tsp,sp,t0\\n\\tsd\\tzero,1024\\(sp\\), sd\\tzero,, which couples the testcase to exact backend lowering details.
- Attribute handling through mode, DI is part of the observable contract.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables -fno-stack-protector --param stack-clash-protection-guard-size=16, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for li\\tt0,65536, sub\\tsp,sp,t0\\n\\tsd\\tzero,1024\\(sp\\), sd\\tzero,.
- Effective-target prerequisites are supports_stack_clash_protection.
- Reproduction depends on the in-file option set -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables -fno-stack-protector --param stack-clash-protection-guard-size=16.
