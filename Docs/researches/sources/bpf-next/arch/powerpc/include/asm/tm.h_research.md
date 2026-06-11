# Research: sources/bpf-next/arch/powerpc/include/asm/tm.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/tm.h`
Purpose: kernel-side declarations for transactional memory reclaim/recheckpoint/save/restore helpers and the global `tm_suspend_disabled`. Dependencies/integration: includes UAPI TM cause codes and depends on `struct thread_struct` definitions elsewhere; risk/study note: no inline semantics here, but these declarations sit on the path for restoring checkpointed CPU state after TM abort/exception handling.
