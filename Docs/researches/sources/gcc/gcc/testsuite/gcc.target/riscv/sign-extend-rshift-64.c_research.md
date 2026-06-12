# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sign-extend-rshift-64.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `sign-extend-rshift-64.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile target ! riscv_abi_e` case, and the embedded directives define the observable backend contract. It exists to lock down sign-extension through right-shift idioms and whether the backend emits the dedicated narrowing sequence. Scenario-shaping options include -march=rv64gc.

## Important APIs/data structures
- Included headers that provide the effective API: "extend-shift-helpers.h".

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Final validation is deferred to directives such as slli\ta\[0-9\],a\[0-9\],47, srai\ta\[0-9\],a\[0-9\],56, slli\ta\[0-9\],a\[0-9\],34, srai\ta\[0-9\],a\[0-9\],48, srai\ta\[0-9\],a\[0-9\],51, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target ! riscv_abi_e` with effective-target requirements rv64.
- In-source compiler-option dependencies: -march=rv64gc.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-Os" "-Og" "-Oz" "-flto".
- Source-level include dependencies: "extend-shift-helpers.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially slli\ta\[0-9\],a\[0-9\],47, srai\ta\[0-9\],a\[0-9\],56, slli\ta\[0-9\],a\[0-9\],34, srai\ta\[0-9\],a\[0-9\],48, srai\ta\[0-9\],a\[0-9\],51, which couples the testcase to exact backend lowering details.
- It also integrates with neighboring fixture headers such as "extend-shift-helpers.h", which provide shared data tables, helper macros, or target-specific wrappers.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Pattern-combining tests depend on canonical GIMPLE or RTL shapes; small front-end or combiner changes may bypass the exact recognizer being asserted.
- The testcase is also gated by specific options -march=rv64gc, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile target ! riscv_abi_e, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for slli\ta\[0-9\],a\[0-9\],47, srai\ta\[0-9\],a\[0-9\],56, slli\ta\[0-9\],a\[0-9\],34, srai\ta\[0-9\],a\[0-9\],48, srai\ta\[0-9\],a\[0-9\],51.
- Effective-target prerequisites are rv64.
- Reproduction depends on the in-file option set -march=rv64gc.
