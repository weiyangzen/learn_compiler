# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/smaxf.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `smaxf.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down selection of hardware max instructions instead of compare-and-branch sequences. The main callable surface is smaxf. Scenario-shaping options include -ffinite-math-only -fno-signed-zeros -dp.

## Important APIs/data structures
- Function definitions in the file: smaxf.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly are smaxf.
- Final validation is deferred to directives such as \ttail\tfmaxf\t, \tfge\\.s\t, \tfmax\\.s\t\[^\n\]* smaxsf3\n, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements hard_float.
- In-source compiler-option dependencies: -ffinite-math-only -fno-signed-zeros -dp.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \ttail\tfmaxf\t, \tfge\\.s\t, \tfmax\\.s\t\[^\n\]* smaxsf3\n, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -ffinite-math-only -fno-signed-zeros -dp, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \ttail\tfmaxf\t, \tfge\\.s\t, \tfmax\\.s\t\[^\n\]* smaxsf3\n.
- Effective-target prerequisites are hard_float.
- Reproduction depends on the in-file option set -ffinite-math-only -fno-signed-zeros -dp.
