# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/slt-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `slt-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down compare lowering for less-than style conditions across immediate, narrow-type, and combined expression cases. The effective behavior is mostly generated through COMPARISON, COMPARISON_IMM. Scenario-shaping options include -march=rv64gc -mabi=lp64d -mbranch-cost=4.

## Important APIs/data structures
- Preprocessor-generated API surface: COMPARISON(TYPE, OP, OPN, RESULT_TRUE, RESULT_FALSE), COMPARISON(int64_t, >, GT1, 2, 3), COMPARISON(int64_t, >, GT2, 5, 6), COMPARISON(int64_t, <, LT1, 2, 3), COMPARISON(int64_t, <, LT2, 5, 6), COMPARISON(int64_t, >=, GE1, 3, 2), COMPARISON(int64_t, >=, GE2, 6, 5), COMPARISON(int64_t, <=, LE1, 3, 2), COMPARISON(int64_t, <=, LE2, 6, 5), COMPARISON(uint64_t, >, GTU1, 2, 3), and 12 more.
- Local macros shaping the test contract: COMPARISON, COMPARISON_IMM.
- Included headers that provide the effective API: <stdint.h>.

## Control flow
- Most effective flow is created by macro expansion, letting a compact file stamp out one narrow backend scenario.
- Raw source flow-shaping constructs include 2 `return` site(s).
- Final validation is deferred to directives such as sgt\\t, sgtu\\t, slt\\t, sltu\\t, slti\\t, xori\\ta0,a0,1, xori\\ta0,a0,3, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gc -mabi=lp64d -mbranch-cost=4.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-Og" "-Os" "-Oz".
- Source-level include dependencies: <stdint.h>.
- Local macro definitions that shape the testcase: COMPARISON, COMPARISON_IMM.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially sgt\\t, sgtu\\t, slt\\t, sltu\\t, slti\\t, xori\\ta0,a0,1, xori\\ta0,a0,3, which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -march=rv64gc -mabi=lp64d -mbranch-cost=4, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for sgt\\t, sgtu\\t, slt\\t, sltu\\t, slti\\t, xori\\ta0,a0,1, xori\\ta0,a0,3.
- Reproduction depends on the in-file option set -march=rv64gc -mabi=lp64d -mbranch-cost=4.
