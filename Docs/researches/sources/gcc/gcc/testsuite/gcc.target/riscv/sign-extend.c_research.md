# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sign-extend.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `sign-extend.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile target riscv64*-*-*` case, and the embedded directives define the observable backend contract. It exists to lock down sign-extension simplification across arithmetic and logical expressions. The main callable surface is foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11. Scenario-shaping options include -march=rv64gc -mabi=lp64.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 11 `return` site(s).
- Named entry points participating directly are foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11.
- Final validation is deferred to directives such as \msubw, \maddw, \maddiw, \mmulw, \mdivw, \mdivuw, \mremw, \mremuw, and 2 more, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target riscv64*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gc -mabi=lp64.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \msubw, \maddw, \maddiw, \mmulw, \mdivw, \mdivuw, \mremw, \mremuw, and 2 more, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Pattern-combining tests depend on canonical GIMPLE or RTL shapes; small front-end or combiner changes may bypass the exact recognizer being asserted.
- The testcase is also gated by specific options -march=rv64gc -mabi=lp64, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile target riscv64*-*-*, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \msubw, \maddw, \maddiw, \mmulw, \mdivw, \mdivuw, \mremw, \mremuw, \mnegw, \msext\.w\M.
- Reproduction depends on the in-file option set -march=rv64gc -mabi=lp64.
