# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/shorten-memrefs-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `shorten-memrefs-2.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down the `shorten_memrefs` pass and whether it rewrites memory references only when compressed-addressing profitability is real. The main callable surface is store1a, store2a, load1r, load2r. Scenario-shaping options include -march=rv32imc -mabi=ilp32 -fno-late-combine-instructions.

## Important APIs/data structures
- Function definitions in the file: store1a, store2a, load1r, load2r.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 2 `return` site(s).
- Named entry points participating directly are store1a, store2a, load1r, load2r.
- Final validation is deferred to directives such as store1a:\n(\t?\\.\[^\n\]*\n)*\taddi, store2a:\n(\t?\\.\[^\n\]*\n)*\taddi, load1r:\n(\t?\\.\[^\n\]*\n)*\taddi, load2r:\n(\t?\\.\[^\n\]*\n)*\taddi, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv32imc -mabi=ilp32 -fno-late-combine-instructions.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "*" "-Os".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially store1a:\n(\t?\\.\[^\n\]*\n)*\taddi, store2a:\n(\t?\\.\[^\n\]*\n)*\taddi, load1r:\n(\t?\\.\[^\n\]*\n)*\taddi, load2r:\n(\t?\\.\[^\n\]*\n)*\taddi, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -march=rv32imc -mabi=ilp32 -fno-late-combine-instructions, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for store1a:\n(\t?\\.\[^\n\]*\n)*\taddi, store2a:\n(\t?\\.\[^\n\]*\n)*\taddi, load1r:\n(\t?\\.\[^\n\]*\n)*\taddi, load2r:\n(\t?\\.\[^\n\]*\n)*\taddi.
- Reproduction depends on the in-file option set -march=rv32imc -mabi=ilp32 -fno-late-combine-instructions.
