# Research: sources/bpf-next/drivers/fpga/dfl-afu-dma-region.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-afu-dma-region.c`
- Purpose: DMA-region manager for DFL AFU devices, pinning user memory, DMA-mapping it, and tracking mapped regions in an rbtree.
- Important symbols: `afu_dma_map_region()` validates page alignment, pins pages, requires physically contiguous pages, maps them with `dma_map_page()`, and inserts a `dfl_afu_dma_region`; `afu_dma_unmap_region()` removes only non-`in_use` regions.
- Dependencies/integration: stores regions in `struct dfl_afu::dma_regions`; uses `account_locked_vm()`, `pin_user_pages_fast()`, and parent DMA ops from `dfl_fpga_fdata_to_parent()`.
- Risks: only physically contiguous pinned user memory is accepted, which is restrictive and user-visible; region teardown depends on current task `mm` for `account_locked_vm`; failure/unmap ordering is careful but any misuse of `in_use` by other code would leak mappings.
- Study notes: lookup semantics distinguish exact-start (`size == 0`) from containment lookup; overlap prevention happens in `afu_dma_region_add()`.
