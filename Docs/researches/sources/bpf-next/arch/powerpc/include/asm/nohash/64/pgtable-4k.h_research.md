# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgtable-4k.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgtable-4k.h`
- Purpose: 64-bit non-hash page-table geometry for 4K pages and 4-level tables.
- Important symbols/config: `PTE/PMD/PUD/PGD_INDEX_SIZE`, derived shifts/sizes/masks, `p4d_*` helpers, and `remap_4k_pfn()` alias.
- Dependencies/integration: included by `asm/nohash/64/pgtable.h`; shapes all higher-level walk/population logic.
- Risks/study notes: `p4d_bad()` being `p4d_val == 0` is unusual but consistent with this representation; no masked bits at any upper level means upper entries are treated as aligned pointers.
