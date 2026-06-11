# Research: sources/bpf-next/arch/mips/include/uapi/asm/sembuf.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/sembuf.h`
- UAPI layout for `semid64_ds` with different 64-bit vs 32-bit packing.
- Key detail: 32-bit layout uses trailing high-word fields for times instead of spare 64-bit padding.
- Study note: another SysV IPC ABI structure where packing details matter more than logic.
