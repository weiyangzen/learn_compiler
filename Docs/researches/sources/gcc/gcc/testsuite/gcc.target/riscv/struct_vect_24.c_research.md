# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/struct_vect_24.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `struct_vect_24.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down vectorized stack-clash probing when a large vectorized loop and deliberate spilling coexist. The effective behavior is mostly generated through REPEAT8, REPEAT50, DECLARE, INC, TEST_LOOP, TEST. Scenario-shaping options include -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection -fno-stack-protector.

## Important APIs/data structures
- Preprocessor-generated API surface: REPEAT8(X, P), REPEAT8(X,), REPEAT8(X, 1), REPEAT8(X, 2), REPEAT8(X, 3), REPEAT8(X, 4), REPEAT50(X), REPEAT50(DECLARE), REPEAT50(INC), DECLARE(N), and 6 more.
- Local macros shaping the test contract: N, S, REPEAT8, REPEAT50, DECLARE, INC, TEST_LOOP, TEST.
- GCC attributes participating in semantics: noinline.
- Included headers that provide the effective API: <stdint.h>.

## Control flow
- Most effective flow is created by macro expansion, letting a compact file stamp out one narrow backend scenario.
- Raw source flow-shaping constructs include 1 `for` loop(s).
- Final validation is deferred to directives such as sd\tzero,1024\(sp\), bge\tt1,t0,.[^\\r\\n]*, sub\s+t1,t1,t0, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements supports_stack_clash_protection.
- In-source compiler-option dependencies: -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection -fno-stack-protector.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0" "-O1" "-O2" "-Og" "-Os" "-Oz" "-funroll-loops".
- Source-level include dependencies: <stdint.h>.
- Local macro definitions that shape the testcase: N, S, REPEAT8, REPEAT50, DECLARE, INC, TEST_LOOP, TEST.
- Attribute parsing depends on GCC honoring: noinline.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially sd\tzero,1024\(sp\), bge\tt1,t0,.[^\\r\\n]*, sub\s+t1,t1,t0, which couples the testcase to exact backend lowering details.
- Attribute handling through noinline is part of the observable contract.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- The testcase is also gated by specific options -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection -fno-stack-protector, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for sd\tzero,1024\(sp\), bge\tt1,t0,.[^\\r\\n]*, sub\s+t1,t1,t0.
- Effective-target prerequisites are supports_stack_clash_protection.
- Reproduction depends on the in-file option set -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection -fno-stack-protector.
