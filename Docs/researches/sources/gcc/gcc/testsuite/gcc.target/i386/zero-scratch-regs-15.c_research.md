# Research: sources/gcc/gcc/testsuite/gcc.target/i386/zero-scratch-regs-15.c

## Purpose
- Validates `-fzero-call-used-regs` handling on x86 by scanning assembler for the exact registers or instructions that should, or should not, be cleared in the function epilogue.

## Important APIs/Data Structures
- Defines the executable test surface in `foo`.
- Important compiler-exposed entry points are `_call_used_regs`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -fzero-call-used-regs=skip -fno-stack-protector -fno-PIC`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-not "vzeroall"; scan-assembler-not "%xmm"; scan-assembler-not "xorl\[ \t\]+%"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- It also depends on externally provided symbols such as `foo`, which are either libc functions or harness-visible declarations.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2 -fzero-call-used-regs=skip -fno-stack-protector -fno-PIC`.
- Primary pass/fail signal: `scan-assembler-not "vzeroall"` plus additional scan directives.
