# Research: sources/bpf-next/arch/microblaze/include/asm/fixmap.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/fixmap.h`
Purpose: compile-time fixed virtual-address definitions, especially highmem `kmap` slots. Key symbols are `FIXADDR_TOP`, enum `fixed_addresses`, `__set_fixmap()`, `FIXADDR_START`, and `FIXMAP_PAGE_NOCACHE`; dependencies include `CONFIG_HIGHMEM` and generic fixmap helpers.
