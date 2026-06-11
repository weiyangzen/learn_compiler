# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/32/pgalloc.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pgalloc.h`
- Purpose: 32-bit non-hash PMD population helpers.
- Important symbols/config: no real PMD allocation/free, just `pmd_populate_kernel()` and `pmd_populate()` that encode either virtual or physical PTE-page addresses depending on `CONFIG_BOOKE`.
- Dependencies/integration: this is the lowest-level bridge between generic page-table allocation and arch-specific PMD encoding.
- Risks/study notes: BookE stores kernel virtual addresses in PMDs while others store physical addresses; many page-walk helpers depend on that distinction.
