# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/stack-check-13.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-check-13.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down stack-clash protection probing order, CFA updates, and frame growth sequences on RISC-V. The main callable surface is t3. Scenario-shaping options include -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables.

## Important APIs/data structures
- Function definitions in the file: t3.
- Preprocessor-generated API surface: ARG32(X), ARG384(X), ARG384(__int128), ARG384(1).
- Local macros shaping the test contract: ARG32, ARG384.

## Control flow
- Stack-check tests keep application logic trivial and force most observable behavior into function entry, probing loops, and the compiler-generated frame-growth sequence.
- Raw source flow-shaping constructs include 1 `if` condition(s), 2 `return` site(s).
- Named entry points participating directly are t3.
- Final validation is deferred to directives such as sub\\tsp,sp,t0\\n\\tsd\\tzero,1024\\(sp\\), so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements supports_stack_clash_protection.
- In-source compiler-option dependencies: -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-g".
- Local macro definitions that shape the testcase: ARG32, ARG384.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially sub\\tsp,sp,t0\\n\\tsd\\tzero,1024\\(sp\\), which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for sub\\tsp,sp,t0\\n\\tsd\\tzero,1024\\(sp\\).
- Effective-target prerequisites are supports_stack_clash_protection.
- Reproduction depends on the in-file option set -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection -fno-asynchronous-unwind-tables -fno-unwind-tables.
