# Research: sources/bpf-next/arch/s390/include/asm/uprobes.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/uprobes.h`
Minimal s390 uprobes architecture state: breakpoint opcode (`0x0002`), slot size, and saved instruction/PER metadata in `struct arch_uprobe`. The visible design is compact and instruction-size-specific, with 3-opcode scratch space for original/XOL instruction handling.
