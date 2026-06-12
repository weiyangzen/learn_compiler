# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/save-restore-9.c

## Purpose
This file is a GCC testsuite runtime testcase named `save-restore-9.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `run` case, and the embedded directives define the observable backend contract. It exists to lock down RISC-V `-msave-restore` prologue and epilogue expansion, including callee-saved register preservation across calls and tail-call edges. The main callable surface is __attribute__, main. Scenario-shaping options include -msave-restore.

## Important APIs/data structures
- Function definitions in the file: __attribute__, main.
- GCC builtins used directly: __builtin_abort.
- GCC attributes participating in semantics: noinline, noclone.

## Control flow
- Save/restore tests enter one small function, perturb callee-saved state or CFA bookkeeping, then call out so prologue and epilogue synthesis dominate the result.
- Raw source flow-shaping constructs include 1 `if` condition(s), 3 `return` site(s).
- Named entry points participating directly are __attribute__, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements none.
- In-source compiler-option dependencies: -msave-restore.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-O0".
- Attribute parsing depends on GCC honoring: noinline, noclone.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Attribute handling through noinline, noclone is part of the observable contract.
- Runtime harnesses integrate with libc or compiler builtins by aborting immediately on the first semantic mismatch.

## Risks
- Prologue and epilogue tests are sensitive to register allocation, frame layout, and unwind-policy tuning, so unrelated backend changes can move or rename the checked instructions.
- The testcase is also gated by specific options -msave-restore, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is run, which is the primary build or execution signal for this file.
- For runtime cases, success means the harness finishes without hitting `__builtin_abort` or `abort` while iterating the embedded edge-case data.
- Reproduction depends on the in-file option set -msave-restore.
