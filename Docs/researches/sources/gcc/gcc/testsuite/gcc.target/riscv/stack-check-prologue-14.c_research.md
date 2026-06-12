# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/stack-check-prologue-14.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-check-prologue-14.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down stack-clash protection probing order, CFA updates, and frame growth sequences on RISC-V. The main callable surface is f. Scenario-shaping options include -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection --param stack-clash-protection-guard-size=16 -fomit-frame-pointer -momit-leaf-frame-pointer -fno-stack-protector.

## Important APIs/data structures
- Function definitions in the file: f.
- GCC attributes participating in semantics: noreturn.

## Control flow
- Stack-check tests keep application logic trivial and force most observable behavior into function entry, probing loops, and the compiler-generated frame-growth sequence.
- Raw source flow-shaping constructs include 1 `if` condition(s).
- Named entry points participating directly are f.
- Final validation is deferred to directives such as sd\tzero,1024\(sp\), sd\tra,8\(sp\), so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements supports_stack_clash_protection.
- In-source compiler-option dependencies: -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection --param stack-clash-protection-guard-size=16 -fomit-frame-pointer -momit-leaf-frame-pointer -fno-stack-protector.
- Attribute parsing depends on GCC honoring: noreturn.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially sd\tzero,1024\(sp\), sd\tra,8\(sp\), which couples the testcase to exact backend lowering details.
- Attribute handling through noreturn is part of the observable contract.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection --param stack-clash-protection-guard-size=16 -fomit-frame-pointer -momit-leaf-frame-pointer -fno-stack-protector, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for sd\tzero,1024\(sp\), sd\tra,8\(sp\).
- Effective-target prerequisites are supports_stack_clash_protection.
- Reproduction depends on the in-file option set -O2 -march=rv64gc -mabi=lp64d -fstack-clash-protection --param stack-clash-protection-guard-size=16 -fomit-frame-pointer -momit-leaf-frame-pointer -fno-stack-protector.
