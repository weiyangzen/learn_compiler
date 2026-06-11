# Research: sources/binutils-gdb/gdb/tic6x-linux-tdep.c

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tic6x-linux-tdep.c`
Purpose: GNU/Linux ABI layer for TI C6x, adding signal-trampoline unwinding, syscall next-PC handling, DSBT solib support, and Linux breakpoint selection. Important symbols/config: sigframe layout constants (`TIC6X_SP_RT_SIGFRAME`, `TIC6X_SIGINFO_SIZE`, `TIC6X_STACK_T_SIZE`), `tic6x_register_sigcontext_offset`, `tic6x_linux_rt_sigreturn_init`, `tic6x_linux_syscall_next_pc`, and `tic6x_uclinux_init_abi`. Dependencies: `linux-tdep`, `tic6x-tdep`, `trad-frame`, `tramp-frame`, ELF attributes (`Tag_ISA`), and DSBT solib ops. Integration: extends the generic C6x architecture with Linux-specific unwinding and runtime behavior during GDB arch initialization. Risks/study notes: the sigframe/register offsets are kernel-layout-dependent and hard-coded; breakpoint opcode choice varies by ISA tag and endianness, so incorrect ELF attributes would give bad software breakpoints.
