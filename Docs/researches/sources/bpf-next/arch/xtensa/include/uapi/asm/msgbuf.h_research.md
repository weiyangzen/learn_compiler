# Research: sources/bpf-next/arch/xtensa/include/uapi/asm/msgbuf.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/uapi/asm/msgbuf.h`
Purpose: UAPI `msqid64_ds` layout with endian-dependent timestamp word ordering. Integration role: SysV message queue ABI. Risks/study notes: big/little-endian split is the main hazard.
