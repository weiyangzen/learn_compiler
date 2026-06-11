# Research: sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu.c

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu.c`
- Purpose: common MMU orchestration layer. It selects DR vs HR page-table backends, chooses DRAM vs host MMU properties, provides shared map/unmap wrappers, VA→PA translation, cache invalidation, prefetch workqueue handling, and shared HOP/page-table allocation helpers.
- Important symbols: `hl_mmu_init/fini`, `hl_mmu_ctx_init/fini`, `hl_mmu_map_page`, `hl_mmu_unmap_page`, `hl_mmu_map_contiguous`, `hl_mmu_unmap_contiguous`, `hl_mmu_get_tlb_info`, `hl_mmu_va_to_pa`, `hl_mmu_if_set_funcs`, plus the `hl_mmu_hr_*` and `hl_mmu_dr_*` helper families.
- Dependencies/config: heavily driven by `hdev->asic_prop.{dmmu,pmmu,pmmu_huge}`, `hdev->mmu_func[]`, and `hdev->asic_funcs` callbacks (`scramble_addr`, `descramble_addr`, `read_pte`, `write_pte`, invalidate/prefetch hooks, coherent DMA alloc/free). Tracepoints are emitted for map/unmap and ELBI-related flows elsewhere.
- Integration role: this is the stable dispatch surface used by the rest of the driver; ASIC-specific MMU implementations only fill `mmu_func[]` and `asic_funcs`, while this file manages locking (`mmu_lock`), page splitting, cleanup, and shared data-path conventions.
- Risks: `hl_mmu_ctx_init()`’s HR-init failure path calls DR `fini(hdev)` instead of DR `ctx_fini(ctx)`, which looks like mismatched cleanup. `hl_mmu_get_funcs()` ignores `is_dram_addr`, so backend choice is residency-only. `hl_mmu_map_page()` logs critical misalignment but does not abort. Contiguous map/unmap wrappers only accept ranges fully contained in one MMU region.
- Study notes: follow `pgt_info` lifetime separately for HR and DR helpers; `hl_mmu_pa_page_with_offset()` contains special handling for non-power-of-two DRAM page sizes, which is one of the more architecture-sensitive paths.
