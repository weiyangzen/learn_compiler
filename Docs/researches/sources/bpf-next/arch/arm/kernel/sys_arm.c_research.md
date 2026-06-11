# Research: sources/bpf-next/arch/arm/kernel/sys_arm.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/sys_arm.c`
Defines the ARM-specific syscall wrapper `sys_arm_fadvise64_64()` to present the ARM ABI’s argument ordering for 64-bit `loff_t` values while delegating to `ksys_fadvise64_64(fd, offset, len, advice)`. Dependencies are only generic syscall/MM headers plus `asm/syscalls.h`; this file’s role is ABI glue, with essentially no internal policy beyond preserving the calling convention.
