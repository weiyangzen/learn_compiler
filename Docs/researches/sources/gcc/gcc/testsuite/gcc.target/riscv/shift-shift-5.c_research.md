# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/shift-shift-5.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `shift-shift-5.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down fusion or canonicalization of nested shifts into the intended RISC-V shift sequence. The main callable surface is sub. Scenario-shaping options include -march=rv64gc -mabi=lp64d.

## Important APIs/data structures
- Function definitions in the file: sub.
- Important data structures and aliases: structs s, unions u.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly are sub.
- Final validation is deferred to directives such as \msrliw, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gc -mabi=lp64d.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-Og".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \msrliw, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Pattern-combining tests depend on canonical GIMPLE or RTL shapes; small front-end or combiner changes may bypass the exact recognizer being asserted.
- The testcase is also gated by specific options -march=rv64gc -mabi=lp64d, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \msrliw.
- Reproduction depends on the in-file option set -march=rv64gc -mabi=lp64d.
