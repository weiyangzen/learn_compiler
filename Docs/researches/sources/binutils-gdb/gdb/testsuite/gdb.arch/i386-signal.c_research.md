# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-signal.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-signal.c`
Purpose: synthetic signal-frame unwinding testcase. `main` calls `setup`, and inline assembly creates a fake call stack that jumps into `func`, then defines a `.cfi_signal_frame` block at `sigframe` so DWARF unwinding should recognize it as a signal trampoline. Dependency is GAS support for `.cfi_signal_frame`; risk is explicit reliance on unwinder selection, including the extra `nop` to keep epilogue unwinding from winning.
