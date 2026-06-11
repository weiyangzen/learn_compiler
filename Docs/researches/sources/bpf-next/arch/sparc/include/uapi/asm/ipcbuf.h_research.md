# Research: sources/bpf-next/arch/sparc/include/uapi/asm/ipcbuf.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/ipcbuf.h`
Purpose: define SPARC `ipc64_perm` layout for SysV IPC. Important symbols: `struct ipc64_perm` with 32/64-bit padding choices. Integration/risk/study: the extra padding is explicitly for kernel/userspace exchange stability.
