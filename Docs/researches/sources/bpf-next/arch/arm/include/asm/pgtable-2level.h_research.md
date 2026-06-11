# Research: sources/bpf-next/arch/arm/include/asm/pgtable-2level.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgtable-2level.h`
Purpose: classic ARM Linux page-table layout and software PTE-bit definitions atop short descriptors. Key symbols/config: table geometry (`PTRS_PER_*`, shifts/sizes), Linux-only PTE flags (`L_PTE_*`), memory-type encodings (`L_PTE_MT_*`), trivial folded-PUD helpers, PMD manipulation helpers, and `set_pte_ext()`. Dependencies/integration: sits between generic MM and ARM-specific hardware walker layout; relies on `cpu_set_pte_ext()` and cache/TLB helpers. Risks/study notes: the “Linux PTE + hardware PTE” stacked layout is the key study point, especially emulated dirty/young bits and the noted stale-TLB behavior when clearing young bits.
