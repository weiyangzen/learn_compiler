# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/stack-check-prologue-16.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-check-prologue-16.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down stack-clash protection probing order, CFA updates, and frame growth sequences on RISC-V. The main callable surface is f2. Scenario-shaping options include -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection.

## Important APIs/data structures
- Function definitions in the file: f2.
- Preprocessor-generated API surface: REPEAT8(X, P), REPEAT8(X, 0), REPEAT8(X, 1), REPEAT8(X, 2), REPEAT8(X, 3), REPEAT8(X, 4), REPEAT40(X), REPEAT40(DECLARE), REPEAT40(INC), DECLARE(N), and 1 more.
- Local macros shaping the test contract: REPEAT8, REPEAT40, DECLARE, INC.

## Control flow
- Stack-check tests keep application logic trivial and force most observable behavior into function entry, probing loops, and the compiler-generated frame-growth sequence.
- Raw source flow-shaping constructs include 1 `for` loop(s).
- Named entry points participating directly are f2.
- Final validation is deferred to directives such as sd\tzero,1024\(sp\), so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements supports_stack_clash_protection.
- In-source compiler-option dependencies: -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection.
- Local macro definitions that shape the testcase: REPEAT8, REPEAT40, DECLARE, INC.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially sd\tzero,1024\(sp\), which couples the testcase to exact backend lowering details.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for sd\tzero,1024\(sp\).
- Effective-target prerequisites are supports_stack_clash_protection.
- Reproduction depends on the in-file option set -O3 -march=rv64gcv -mabi=lp64d -fstack-clash-protection.
