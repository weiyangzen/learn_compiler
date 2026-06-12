# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_fmax_zvfh_run-3.c

## Purpose
Runtime GCC testsuite harness that includes its sibling conditional-vectorization source, initializes sample inputs, executes the generated loop kernels, and aborts if scalar semantics and vectorized results diverge.

## Important APIs/Data Structures
- Functions defined here: main (void)
- Macro layer drives most coverage: N, TEST_LOOP
- Listed-source includes tie this file to sibling test assets: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_fmax_zvfh-3.c
- External dependencies referenced by include: math.h
- `__builtin_abort()` is the failure mechanism for semantic mismatches.

## Control Flow
- The core execution path is dominated by 2 `for` loop(s), which is what GCC’s RVV vectorizer is expected to recognize.
- Conditional behavior appears in 1 `if` site(s), usually modeling a masked lane update, predicated reduction, or early-exit condition.
- Runtime harnesses follow a two-phase flow: initialize deterministic inputs, call the kernel, then validate every result against scalar semantics.
- Empty memory-clobber asm statements are used to inhibit unwanted optimization and keep the intended memory effects visible to the compiler.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-additional-options "-mrvv-vector-bits=scalable -fno-vect-cost-model -fno-signaling-nans" 
- Floating-point exception/NaN-related flags narrow semantic constraints to match the vector instruction family being asserted.

## Integration Points
- This source integrates with sibling test assets by textual inclusion: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_fmax_zvfh-3.c
- The runtime entry point is `main`, which lets the DejaGnu harness validate semantic correctness on a RISC-V vector-capable target instead of only matching text in dumps.
- Half-precision coverage links this file to the RVV `zvfh` feature subset and to frontend support for `_Float16`.

## Risks
- Floating-point flags intentionally weaken IEEE guarantees; that helps trigger RVV idioms but can mask issues that would appear under stricter FP modes.
- Runtime coverage is deterministic but narrow; the chosen sizes and values validate representative behavior, not exhaustive corner cases such as NaNs, signed zero, or overflow edges unless explicitly encoded.
- Run files depend textually on sibling compile sources, so changes in the included source can alter both semantic coverage and the runtime harness simultaneously.

## Test/Build Signals
- Harness mode and options: dg-additional-options "-mrvv-vector-bits=scalable -fno-vect-cost-model -fno-signaling-nans" 
- Local test constants shape coverage: N=99
- Failure signal is immediate process termination via `__builtin_abort()` on the first mismatch.
