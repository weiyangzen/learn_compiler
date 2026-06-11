# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vram.c

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram.c`
Purpose: probes and describes device local memory (VRAM/HBM) regions, including BAR visibility, usable size, per-tile offsets, and special flat-CCS calculations.

Important symbols/configuration: `xe_vram_probe()`, `xe_vram_region_alloc()`, `tile_vram_size()`, `determine_lmem_bar_size()`, `get_flat_ccs_offset()`, `vram_region_init()`, plus getters for IO start/size, DPA base, usable size, and physical size.

Dependencies: PCI BAR/resource APIs, MMIO register reads (`SG_TILE_ADDR_RANGE`, `GSMBASE`, flat CCS registers), SR-IOV VF helpers, TTM VRAM manager types, and tile/device topology.

Integration role: establishes the memory-region metadata that later BO placement, migration, and pagemap logic use. It also sets the shared and per-tile CPU mappings for visible VRAM.

Risks: hardware-specific sizing logic is platform-sensitive, especially DG1, flat CCS layouts, and SR-IOV VF offset synthesis. Small-BAR handling means `io_size` may be smaller than usable/physical size, so callers must not assume CPU visibility implies total capacity. `get_flat_ccs_offset()` depends on forcewake and exact register interpretation.

Study notes: the main flow is `xe_vram_probe()` -> per-tile `tile_vram_size()` -> `vram_region_init()`. Pay attention to the distinction between `actual_physical_size`, `usable_size`, and `io_size`; those are intentionally different.
