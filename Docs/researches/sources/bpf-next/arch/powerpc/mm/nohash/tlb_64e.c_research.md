# Research: sources/bpf-next/arch/powerpc/mm/nohash/tlb_64e.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb_64e.c`
Implements 64-bit Book3E TLB and page-size initialization. Global knobs include `mmu_pte_psize`, `mmu_vmemmap_psize`, `book3e_htw_mode`, `linear_map_top`, and `extlb_level_exc`; `setup_page_sizes()` discovers supported direct/indirect sizes from MMU SPRs, `early_init_this_mmu()` programs MAS4 and bolts part of RAM into TLB CAMs, and `tlb_flush_pgtable()` handles freeing of PTE pages for either HW tablewalk or virtual-page-table modes.

Dependencies are SPR probing, exception patching, CAM mapping helpers from `e500.c`, and memblock memory limits. Integration role is the 64-bit Book3E nohash bootstrap and TLB-miss-mode selector. Risks: page-size capability discovery is hardware-version-specific, `linear_map_top` is aggressively enforced as a permanent RAM ceiling, and only a quarter of TLB1 entries are reserved for the bolted linear map.
