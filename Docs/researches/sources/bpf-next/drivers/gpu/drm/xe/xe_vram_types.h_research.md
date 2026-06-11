# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vram_types.h

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram_types.h`
Purpose: defines the VRAM region data structure used by probing, placement, and optional pagemap migration support.

Important symbols/configuration: `struct xe_vram_region` fields `io_start`, `io_size`, `dpa_base`, `usable_size`, `actual_physical_size`, `mapping`, `ttm`, `placement`, and optional pagemap fields `migrate` / `dpagemap_cache`.

Dependencies: TTM VRAM manager types and optional DRM pagemap support under `CONFIG_DRM_XE_PAGEMAP`.

Integration role: captures the distinction between physical VRAM size, CPU-visible BAR window, and allocatable placement identity, which later memory-management code consumes.

Risks: the comments make clear that `io_size` can be much smaller than `usable_size`; code that assumes full CPU visibility would be wrong on small-BAR systems.

Study notes: use this structure as the vocabulary for interpreting `xe_vram.c`.
