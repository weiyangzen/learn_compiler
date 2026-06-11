# Research: sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_general.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_general.h`
- Purpose: common MMU geometry/constants shared across Habanalabs MMU implementations.
- Important symbols: page shift/size macros, PTE flag masks (`PAGE_PRESENT_MASK`, `SWAP_OUT_MASK`, `LAST_MASK`, `FLAGS_MASK`), hop architecture depths, `HOP_PHYS_ADDR_MASK`, `HL_PTE_SIZE`, 512-entry table sizing, `enum mmu_hop_num`.
- Dependencies/integration: assumes `u64`, `MAX_ASID`, and `_BITUL` exist from included kernel context; used by MMU table builders and walkers.
- Risks/study notes: many masks are magic hardware values; `HOP0_512_PTE_TABLES_TOTAL_SIZE` depends on external `MAX_ASID`, so the real memory footprint is hidden from this header alone.
