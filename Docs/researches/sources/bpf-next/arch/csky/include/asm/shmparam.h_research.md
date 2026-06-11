# Research: sources/bpf-next/arch/csky/include/asm/shmparam.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/shmparam.h`
Defines `SHMLBA` as `4 * PAGE_SIZE` and forces the architecture-specific shared-memory alignment rule. This affects SysV SHM attachment alignment in generic MM code. Risk is behavioral compatibility if userspace assumes a different low-boundary alignment.
