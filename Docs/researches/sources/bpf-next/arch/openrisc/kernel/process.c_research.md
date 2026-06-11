# Research: sources/bpf-next/arch/openrisc/kernel/process.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/process.c`
- Purpose: process/thread machine hooks: reboot/poweroff, idle, `copy_thread`, `start_thread`, context switch wrapper, ELF dump.
- Important symbols: `current_thread_info_set[NR_CPUS]`, `copy_thread()`, `__switch_to()`, `dump_elf_thread()`.
- Dependencies/integration: interlocks with `entry.S` `_switch`/`ret_from_fork`, FPU save/restore, `thread_info.ksp`, and signal/exec setup.
- Risks/study notes: new-thread stack layout uses two `pt_regs` frames separated by redzones; kernel threads rely on `gpr20/gpr22` convention; `dump_elf_thread()` writes extra trailing zeros beyond exported UAPI core set.
