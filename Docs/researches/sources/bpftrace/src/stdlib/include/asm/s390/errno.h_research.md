# Research: sources/bpftrace/src/stdlib/include/asm/s390/errno.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/errno.h`
Purpose: expose s390 errno assignments. Important symbols/integration: same extended errno table and aliases as the RISC-V copy, layered on `asm-generic/errno-base.h`; serves ABI-stable syscall/user constant definitions. Risks/study notes: value drift versus the kernel UAPI would break expectations, but the file itself is a straightforward constant table.
