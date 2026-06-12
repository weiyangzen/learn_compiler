# Research: sources/gcc/gcc/testsuite/gcc.target/i386/zero-scratch-regs-30.c

## Purpose
- Validates `-fzero-call-used-regs` handling on x86 by scanning assembler for the exact registers or instructions that should, or should not, be cleared in the function epilogue.

## Important APIs/Data Structures
- Defines the executable test surface in `ret_x87_cplx`.
- Important compiler-exposed entry points are `_x87_cplx`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -fzero-call-used-regs=all`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-times "fldz" 8 { target ia32; scan-assembler-times "fstp\[ \t\]+%st\\(0\\)" 8 { target ia32; scan-assembler-times "fldz" 6 { target { ! ia32`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2 -fzero-call-used-regs=all`.
- Primary pass/fail signal: `scan-assembler-times "fldz" 8 { target ia32` plus additional scan directives.
