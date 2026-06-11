# Research: sources/bpf-next/arch/riscv/include/asm/vmalloc.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vmalloc.h`
Huge-vmap capability helpers. Under `CONFIG_HAVE_ARCH_HUGE_VMAP` it exports runtime `pgtable_l4_enabled`/`pgtable_l5_enabled`, fixes `IOREMAP_MAX_ORDER=PUD_SHIFT`, and reports PUD support only when 4- or 5-level paging is active while PMD support is always true. Integration role is huge-vmap/ioremap capability negotiation.
