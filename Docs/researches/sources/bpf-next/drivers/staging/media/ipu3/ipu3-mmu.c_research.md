# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-mmu.c

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-mmu.c`
Purpose: implements the IPU3 private MMU: two-level page tables, TLB invalidation, CIO gate halt control, and mapping/unmapping APIs used by the DMA map layer.

Important symbols/configuration:
- Addressing geometry is defined by `IPU3_PT_BITS`, `IPU3_L1PT_SHIFT`, `IPU3_L2PT_SHIFT`, and `IPU3_MMU_ADDRESS_BITS`.
- `struct imgu_mmu` owns the MMU register base, spinlock, dummy page/L2PT, allocated L2PT array, L1PT, and exported geometry.
- `imgu_mmu_alloc_page_table()` creates UC page tables prefilled with a dummy PTE.
- `imgu_mmu_get_l2pt()` lazily allocates L2 tables and installs their PTEs in the L1 table.
- `imgu_mmu_map()` / `imgu_mmu_map_sg()` insert mappings; `imgu_mmu_unmap()` removes them.
- `imgu_mmu_init()` wires up dummy entries, programs `REG_L1_PHYS`, invalidates TLB, and opens external memory access; suspend/resume reprogram the L1 root and halt state.

Dependencies:
- Uses runtime PM, polling helpers, page-table memory attributes (`set_memory_uc/wb`), and hardware MMIO registers defined locally.
- Exported via `struct imgu_mmu_info` in the header and consumed by `ipu3-dmamap.c`.

Integration role:
- Lowest-level memory translation layer for the whole CSS path. All DMA/IOVA allocations in this subset ultimately depend on this code being correct.

Risks:
- Hardware has no valid bit, so invalid mappings rely on a dummy page/table design; bugs can turn faults into silent reads/writes to dummy memory.
- Page-table updates are protected by a spinlock, but freeing L2 page tables is never attempted; tables only grow for driver lifetime.
- Unmap stops when it sees a dummy entry, which matches iommu semantics but assumes mappings are contiguous and present.
- Power-state-sensitive TLB invalidation is conditional through `pm_runtime_get_if_in_use()`, so callers must ensure the MMU is resumed when needed.

Study notes:
- Focus on the dummy-page strategy first; it explains most of the implementation choices.
