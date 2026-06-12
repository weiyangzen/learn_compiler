# Research: sources/gcc/gcc/testsuite/gcc.target/i386/zero-scratch-regs-leafy-2.c

## Purpose
- Validates `-fzero-call-used-regs` handling on x86 by scanning assembler for the exact registers or instructions that should, or should not, be cleared in the function epilogue.

## Important APIs/Data Structures
- Defines the executable test surface in `foo`.
- It also depends on externally provided symbols such as `bar`, which force the function to become nontrivial enough to exercise leafy call-used register clearing.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -fzero-call-used-regs=leafy-gpr -fno-stack-protector -fno-PIC`, which narrows the backend path under test.
- The function performs one call, branches on the returned value, and may perform a second call; that shape matters because leafy register zeroing is only meaningful once call-used registers have live call edges and a non-empty epilogue.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "xorl\[ \t\]+%eax, %eax"` plus additional scan directives, to lock the backend onto the expected zeroing sequence for `%eax`, `%edx`, and `%ecx`.

## Dependencies
- It also depends on externally provided symbols such as `bar`, which are either libc functions or harness-visible declarations.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or epilogue scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2 -fzero-call-used-regs=leafy-gpr -fno-stack-protector -fno-PIC`.
- Primary pass/fail signal: `scan-assembler "xorl\[ \t\]+%eax, %eax"` plus additional scan directives.
