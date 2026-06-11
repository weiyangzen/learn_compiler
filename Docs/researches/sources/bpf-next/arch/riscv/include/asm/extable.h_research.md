# Research: sources/bpf-next/arch/riscv/include/asm/extable.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/extable.h`
Defines the in-memory exception table entry layout and helper rules for relative extables, plus prototypes for general fixup and BPF-specific handlers. Integration is trap fixup and BPF JIT exception recovery; the ABI-relevant point is the struct layout `int,int,short,short`.
