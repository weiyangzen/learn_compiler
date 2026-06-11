# Research: sources/bpf-next/arch/arm/include/asm/syscalls.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/syscalls.h`
Purpose: declarations for ARM-specific syscall entry points, especially OABI compatibility shims. Key symbols/config: `sys_sigreturn`, `sys_rt_sigreturn`, `sys_arm_fadvise64_64`, many `sys_oabi_*` wrappers, and old ABI struct forward declarations. Dependencies/integration: implemented in arch/arm syscall glue and compat paths. Risks/study notes: mostly ABI surface; OABI support significantly expands syscall translation complexity.
