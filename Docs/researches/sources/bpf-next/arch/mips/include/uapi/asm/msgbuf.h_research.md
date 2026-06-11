# Research: sources/bpf-next/arch/mips/include/uapi/asm/msgbuf.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/msgbuf.h`
- MIPS UAPI layout for `msqid64_ds`, with separate 64-bit and 32-bit endian-specific packing.
- Key detail: 32-bit big- and little-endian variants split time fields into low/high words differently.
- Risks/study notes: structure layout is ABI-critical for SysV IPC; endian packing is the main study target.
