# Research: sources/gcc/gcc/testsuite/gcc.target/i386/zero-scratch-regs-31.c

## Purpose
- Validates `-fzero-call-used-regs` handling on x86 by scanning assembler for the exact registers or instructions that should, or should not, be cleared in the function epilogue.

## Important APIs/Data Structures
- Defines the executable test surface in `ret_mmx`.
- Important compiler-exposed entry points are `_size, _mmx`; these are the operations the test is really gating.
- Data representation relies on local typedefs/aggregate wrappers that shape the test data layout.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by effective-target gates `ia32` and compiler options `-O2 -mmmx -fzero-call-used-regs=all-arg`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "pxor\[ \t\]+%mm1, %mm1"; scan-assembler "pxor\[ \t\]+%mm2, %mm2"; scan-assembler-not "pxor\[ \t\]+%mm\[34567\], %mm\[34567\]"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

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
- Key flags: `-O2 -mmmx -fzero-call-used-regs=all-arg`.
- Effective-target guards: `ia32`.
- Primary pass/fail signal: `scan-assembler "pxor\[ \t\]+%mm1, %mm1"` plus additional scan directives.
