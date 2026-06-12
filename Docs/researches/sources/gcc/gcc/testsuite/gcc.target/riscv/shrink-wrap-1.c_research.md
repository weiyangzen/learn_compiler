# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/shrink-wrap-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `shrink-wrap-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down shrink-wrapping of prologues so callee-save setup moves to colder control-flow edges. The main callable surface is f. Scenario-shaping options include -fshrink-wrap.

## Important APIs/data structures
- Function definitions in the file: f.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `if` condition(s).
- Named entry points participating directly are f.
- Final validation is deferred to directives such as bne\ta0,zero,.*\n.*ret, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -fshrink-wrap.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-Os" "-Oz" "-O1" "-Og".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially bne\ta0,zero,.*\n.*ret, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -fshrink-wrap, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for bne\ta0,zero,.*\n.*ret.
- Reproduction depends on the in-file option set -fshrink-wrap.
