# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/shift-and-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `shift-and-2.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile target riscv64*-*-*` case, and the embedded directives define the observable backend contract. It exists to lock down whether shift, arithmetic, and bitwise-and combinations collapse to the expected RV64 word operations without stray sign-extension. The main callable surface is sub2, sub3, sub4, sub5, sub6, sub7, sub8, sub9. Scenario-shaping options include -march=rv64gc -mabi=lp64.

## Important APIs/data structures
- Function definitions in the file: sub2, sub3, sub4, sub5, sub6, sub7, sub8, sub9.
- File-scope objects or declarations: k.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 7 `return` site(s).
- Named entry points participating directly are sub2, sub3, sub4, sub5, sub6, sub7, sub8, sub9.
- Final validation is deferred to directives such as \mandi, \msext\.w\M, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target riscv64*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gc -mabi=lp64.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \mandi, \msext\.w\M, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Pattern-combining tests depend on canonical GIMPLE or RTL shapes; small front-end or combiner changes may bypass the exact recognizer being asserted.
- The testcase is also gated by specific options -march=rv64gc -mabi=lp64, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile target riscv64*-*-*, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \mandi, \msext\.w\M.
- Reproduction depends on the in-file option set -march=rv64gc -mabi=lp64.
