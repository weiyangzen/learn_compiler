# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sched1-spills/spill1.cpp

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `spill1.cpp` under `sources/gcc/gcc/testsuite/gcc.target/riscv/sched1-spills`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down a scheduler regression where instruction scheduling introduced an extra spill in reduced SPEC2017 code. The main callable surface is y. Scenario-shaping options include -O2 -march=rv64gc -mabi=lp64d -save-temps -fverbose-asm.

## Important APIs/data structures
- Function definitions in the file: y.
- File-scope objects or declarations: v, j, w, x.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 3 `for` loop(s).
- Named entry points participating directly are y.
- Final validation is deferred to directives such as %sfp, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=rv64gc -mabi=lp64d -save-temps -fverbose-asm.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "O1" "-Og" "-Os" "-Oz".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially %sfp, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -O2 -march=rv64gc -mabi=lp64d -save-temps -fverbose-asm, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for %sfp.
- Reproduction depends on the in-file option set -O2 -march=rv64gc -mabi=lp64d -save-temps -fverbose-asm.
