# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/mmu-e500.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/mmu-e500.h`
- Purpose: BookE/Book3E MMU and MAS/TLB register definitions plus page-size metadata.
- Important symbols/config: exhaustive `MAS0..MAS8`, `MMUCFG`, `TLBnCFG`, `TLBnPS` bitfields; `mmu_psize_def`, `shift_to_mmu_psize`, `struct tlb_core_data`, and 64-bit Book3E-specific globals like `linear_map_top`/`book3e_htw_mode`.
- Dependencies/integration: fundamental contract for TLB management, page-size encoding, hugepage support, preload behavior, and per-core miss-handler state.
- Risks/study notes: both 32-bit and 64-bit e500/book3e consume this header; HUGETLB preload behavior is encoded by macro, not function, so downstream code branches at compile time.
