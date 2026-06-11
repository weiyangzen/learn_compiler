# Research: sources/bpf-next/arch/arm/include/asm/pgtable.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgtable.h`
Purpose: top-level ARM page-table API, protection encodings, swap-entry encoding, and TLB-visible PTE helpers. Key symbols/config: MMU/nommu split, vmalloc range, user/kernel `pgprot_*`, `PAGE_*` macros, `pte_*` accessors/modifiers, swap entry layout (`__SWP_*`), unmapped-area hooks, and global `swapper_pg_dir`. Dependencies/integration: unifies the chosen 2-level/3-level backend with generic Linux MM. Risks/study notes: protection bits are software-level abstractions later mapped to hardware; swap encoding packs exclusivity into a borrowed PTE bit, so layout changes are ABI-sensitive.
