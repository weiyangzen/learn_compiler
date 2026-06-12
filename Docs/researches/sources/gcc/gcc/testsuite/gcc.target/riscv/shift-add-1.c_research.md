# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/shift-add-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `shift-add-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down combined shift-plus-add code generation and constant materialization choices. The main callable surface is composeFromSurrogate, composeFromSurrogate_2. Scenario-shaping options include -march=rv64gcb -mabi=lp64.

## Important APIs/data structures
- Function definitions in the file: composeFromSurrogate, composeFromSurrogate_2.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 2 `return` site(s).
- Named entry points participating directly are composeFromSurrogate, composeFromSurrogate_2.
- Final validation is deferred to directives such as \tli\t, \tslli\t, \taddw\t, \tadd\t, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gcb -mabi=lp64.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-Og".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \tli\t, \tslli\t, \taddw\t, \tadd\t, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Pattern-combining tests depend on canonical GIMPLE or RTL shapes; small front-end or combiner changes may bypass the exact recognizer being asserted.
- The testcase is also gated by specific options -march=rv64gcb -mabi=lp64, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \tli\t, \tslli\t, \taddw\t, \tadd\t.
- Reproduction depends on the in-file option set -march=rv64gcb -mabi=lp64.
