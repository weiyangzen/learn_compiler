# Research: sources/bpf-next/arch/arc/kernel/process.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/process.c`
This file covers ARC-specific process/thread helpers: TLS syscalls (`arc_settls`, `arc_gettls`), a user cmpxchg syscall fallback for old UP cores, idle entry, `copy_thread()`, `start_thread()`, and ELF ABI validation in `elf_check_arch()`. `copy_thread()` is especially important because it constructs the exact child kernel stack layout consumed by `__switch_to` and `ret_from_fork`. Integration role is task creation and user-thread bootstrap. Risks: stack layout coupling with assembly is strict, and syscall restart/TLS/ELF ABI assumptions are user-visible.
