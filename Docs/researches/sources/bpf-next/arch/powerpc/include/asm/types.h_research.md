# Research: sources/bpf-next/arch/powerpc/include/asm/types.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/types.h`
Purpose: kernel wrapper around UAPI PowerPC types, mainly re-exporting `__vector128` as `vector128`. Dependencies/integration: thin bridge from `<uapi/asm/types.h>`; risk/study note: vector alignment matters for ABI and signal/ptrace data structures.
