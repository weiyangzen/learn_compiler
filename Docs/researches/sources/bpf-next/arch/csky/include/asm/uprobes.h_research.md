# Research: sources/bpf-next/arch/csky/include/asm/uprobes.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/uprobes.h`
Defines C-SKY uprobe metadata, software-breakpoint encoding, and handler prototypes. `UPROBE_SWBP_INSN` uses `USR_BKPT`, `MAX_UINSN_BYTES` is 4, and `struct arch_uprobe` carries copied instruction bytes, simulation metadata, and size. It integrates with `kernel/probes/uprobes.c`; risk is mixed 16/32-bit instruction handling.
