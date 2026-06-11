# Research: sources/bpf-next/arch/sparc/include/asm/compat.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/compat.h`
Purpose: SPARC64 32-bit-compat ABI type/layout definitions. Important symbols: `compat_stat`, `compat_stat64`, IPC structs, `is_compat_task()`, `in_compat_syscall()`, `COMPAT_UTS_MACHINE`, `COMPAT_RLIM_INFINITY`. Dependencies: `CONFIG_COMPAT`, thread flags, trap-type helper. Integration role: defines user-visible struct layouts and runtime detection used by compat syscalls. Risks/study notes: ABI layouts are fixed and sensitive; `in_compat_syscall()` hardcodes trap vector `0x110`.
