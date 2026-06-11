# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/pgtable.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/pgtable.h`
- Purpose: shared non-hash PTE API layer over 32-bit/64-bit variants.
- Important symbols/config: generic `pte_update`, access/dirty/write helpers, `__set_pte_at`, cacheability `pgprot_*` transforms, `PAGE_KERNEL*` definitions, and kernel map/unmap declarations.
- Dependencies/integration: this is the common implementation layer most non-hash MM code uses after platform-specific PTE format selection.
- Risks/study notes: `pte_update` may iterate over multiple entries for huge mappings and triggers 44x icache-flush bookkeeping; `__set_pte_at` has separate sequencing for 64-bit PTEs on PPC32.
