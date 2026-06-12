# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sminf-ieee.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `sminf-ieee.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down selection of hardware min instructions instead of compare-and-branch sequences. The main callable surface is sminf. Scenario-shaping options include -ffinite-math-only -fsigned-zeros -dp.

## Important APIs/data structures
- Function definitions in the file: sminf.

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly are sminf.
- Final validation is deferred to directives such as \t(call|tail)\tfminf\t, \tfmin\\.s\t, \t(fgt\\.s|fle\\.s)\t, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements hard_float.
- In-source compiler-option dependencies: -ffinite-math-only -fsigned-zeros -dp.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \t(call|tail)\tfminf\t, \tfmin\\.s\t, \t(fgt\\.s|fle\\.s)\t, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -ffinite-math-only -fsigned-zeros -dp, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \t(call|tail)\tfminf\t, \tfmin\\.s\t, \t(fgt\\.s|fle\\.s)\t.
- Effective-target prerequisites are hard_float.
- Reproduction depends on the in-file option set -ffinite-math-only -fsigned-zeros -dp.
