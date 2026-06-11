# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/32/pte-44x.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pte-44x.h`
- Purpose: 44x-specific PTE bit layout matching 36-bit-address-capable TLB hardware.
- Important symbols/config: `_PAGE_*` software/hardware bit mapping, `_PMD_*` encodings, `_PTE_NONE_MASK`, and `_PAGE_BASE[_NC]` defaults with SMP coherence handling.
- Dependencies/integration: included by non-hash 32-bit pgtable code; `pgtable-masks.h` derives generic Linux protection macros from these definitions.
- Risks/study notes: comments explain why the bit packing is irregular; upper ERPN bits persist across “none” checks, hence `_PTE_NONE_MASK` is essential.
