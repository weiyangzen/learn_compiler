# Research: sources/binutils-gdb/gdb/sparc64-linux-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-linux-tdep.c`
GNU/Linux SPARC64 ABI support: RT signal trampoline unwinding, ADI-aware signal reporting, syscall-step recovery, core-regset layout, `write_pc`, longjmp target recovery, and Linux ABI setup. Key pieces are `sparc64_linux_rt_sigframe`, `sparc64_linux_report_signal_info`, `sparc64_linux_step_trap`, `sparc64_linux_get_longjmp_target`, and `sparc64_linux_init_abi`; dependencies include tramp-frame, DWARF unwinders, Linux syscall XML, SVR4/Linux solib ops, and shared SPARC64 tdep. Risks/study notes: several features depend on hard-coded glibc/kernel layout assumptions (`jmp_buf`, signal frame offsets), and ADI reporting is best-effort via expression evaluation of `$_siginfo`.
