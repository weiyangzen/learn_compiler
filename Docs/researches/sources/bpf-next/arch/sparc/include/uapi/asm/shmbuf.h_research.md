# Research: sources/bpf-next/arch/sparc/include/uapi/asm/shmbuf.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/shmbuf.h`
Purpose: SPARC shared-memory UAPI structures. Important symbols: `shmid64_ds` and `shminfo64` with 32/64-bit time layout differences. Integration/risk/study: like other SysV IPC headers, padding and field widths matter more than logic.
