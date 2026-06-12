# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/shorten-memrefs-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `shorten-memrefs-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down the `shorten_memrefs` pass and whether it rewrites memory references only when compressed-addressing profitability is real. The main callable surface is store1z, store2z. Scenario-shaping options include -march=rv32imc -mabi=ilp32.

## Important APIs/data structures
- Function definitions in the file: store1z, store2z.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Named entry points participating directly are store1z, store2z.
- Final validation is deferred to directives such as store1z:\n(\t?\\.\[^\n\]*\n)\taddi, store2z:\n(\t?\\.\[^\n\]*\n)\taddi, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv32imc -mabi=ilp32.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-g".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially store1z:\n(\t?\\.\[^\n\]*\n)\taddi, store2z:\n(\t?\\.\[^\n\]*\n)\taddi, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -march=rv32imc -mabi=ilp32, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for store1z:\n(\t?\\.\[^\n\]*\n)\taddi, store2z:\n(\t?\\.\[^\n\]*\n)\taddi.
- Reproduction depends on the in-file option set -march=rv32imc -mabi=ilp32.
