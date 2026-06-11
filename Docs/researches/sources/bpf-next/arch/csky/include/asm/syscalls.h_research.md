# Research: sources/bpf-next/arch/csky/include/asm/syscalls.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/syscalls.h`
Declares C-SKY-specific syscall entrypoints: `sys_cacheflush`, `sys_set_thread_area`, and ABI workaround `sys_csky_fadvise64_64`. Integration is the syscall table and generic prototypes. Study note: `fadvise64_64` exists to adapt ABIv1 argument alignment.
