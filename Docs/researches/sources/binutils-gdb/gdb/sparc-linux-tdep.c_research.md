# Research: sources/binutils-gdb/gdb/sparc-linux-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-linux-tdep.c`
Defines 32-bit GNU/Linux SPARC ABI behavior: signal trampolines, core-regset layout, syscall stepping, signal-number translation, `write_pc`, and Linux-specific gdbarch initialization. Important symbols are `sparc32_linux_sigframe`, `sparc32_linux_rt_sigframe`, `sparc32_linux_core_gregmap`, `sparc_linux_write_pc`, `sparc32_linux_get_syscall_number`, and `sparc32_linux_init_abi`; it depends on tramp-frame, DWARF unwinding, SVR4 solib hooks, Linux syscall XML, and generic `sparc-tdep`. Risks/study notes: signal unwinding uses hard-coded kernel/user ABI offsets from `sigcontext`; `write_pc` must clear `PSR_SYSCALL` to avoid kernel syscall-restart interference; signal mapping intentionally collapses ambiguous pairs like `SIGIO`/`SIGPOLL`.
