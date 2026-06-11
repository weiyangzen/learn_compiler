# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/32/mmu-8xx.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/mmu-8xx.h`
- Purpose: 8xx MMU/TLB register definitions plus page-size/context helpers for software tablewalk hardware.
- Important symbols/config: SPR numbers/bitfields for ITLB/DTLB assist registers, `MD_APG_*` access-group encoding, `mm_context_t` with `pte_frag`, `mmu_psize_def`, `shift_to_mmu_psize`, vmap size-selection helpers, and TLB patch-site externs.
- Dependencies/integration: consumed by 8xx page-table code, KUAP logic, hugepage helpers, and TLB miss handlers. It defines the page-size vocabulary used elsewhere.
- Risks/study notes: comments are important here; Linux overloads hardware bits for accessed/write-protect semantics, so the software/hardware contract is non-obvious and easy to break.
