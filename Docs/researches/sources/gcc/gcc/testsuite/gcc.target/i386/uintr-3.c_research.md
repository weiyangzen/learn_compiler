# Research: sources/gcc/gcc/testsuite/gcc.target/i386/uintr-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/uintr-3.c` is an x86 intrinsic-to-instruction mapping test. It calls target-specific builtins or intrinsics and then uses assembler scans to prove GCC lowers them to the expected machine instructions under the requested feature flags.

## Important APIs/Data Structures
- Defined functions: `UINTR_handler`.
- Named data structures or aliases: `uword_t, struct __uintr_frame`.
- GCC attributes that shape semantics: `mode, __word__, target, general, regs, only, interrupt`.

## Control Flow
Control flow is intentionally empty inside the handler body so the emitted prologue, stack adjustment, and interrupt return sequence dominate the generated code. The test exists to force GCC's interrupt-ABI lowering for a user interrupt handler with a two-argument signature and then inspect the exact assembly that falls out.

## Dependencies
- Direct compile options: `"-O2 -muintr"`.
- Headers used to expose target APIs or harness helpers: `x86gprintrin.h`.

## Integration Points
The critical integration point is x86 interrupt-attribute lowering, especially how the frontend attribute metadata drives backend prologue/epilogue generation for `uiret` and stack cleanup. `dg-final` assembler scans make that ABI-specific emission part of the public regression contract.

## Risks
- Assembler scans are brittle against harmless mnemonic aliases, operand-order changes in emitted text, register allocation differences, or updated pretty-printing that preserves semantics.
- Intrinsic wrappers often overfit exact instruction choice, so backend improvements that legally select an equivalent encoding may require test maintenance.

## Test/Build Signals
- `dg-do`: `compile { target { ! ia32 } }`.
- `dg-options`: `"-O2 -muintr"`.
- `dg-final` and related checks: 2 parsed directives; 2 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `uiret, add\[lq]\[ ]\+\\$8, %\[er\]sp`.
