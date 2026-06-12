# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/snez.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `snez.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down canonical lowering of nonzero tests into `snez` rather than longer compare sequences. The main callable surface is f. Scenario-shaping options include -march=rv64gc -mabi=lp64.

## Important APIs/data structures
- Function definitions in the file: f.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly are f.
- Final validation is deferred to directives such as slli\t, srli\t, snez\t, sext.w\t, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gc -mabi=lp64.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-Og" "-O1".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially slli\t, srli\t, snez\t, sext.w\t, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -march=rv64gc -mabi=lp64, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for slli\t, srli\t, snez\t, sext.w\t.
- Reproduction depends on the in-file option set -march=rv64gc -mabi=lp64.
