# Research: sources/bpf-next/include/drm/ttm/ttm_placement.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/ttm/ttm_placement.h`
Defines TTM memory-type IDs (`SYSTEM`, `TT`, `VRAM`, `PRIV`), placement flags (`CONTIGUOUS`, `TOPDOWN`, `TEMPORARY`, `DESIRED`, `FALLBACK`), and the `ttm_place` / `ttm_placement` descriptors. It integrates into allocation and eviction policy decisions with minimal dependencies; the key risk is semantic, especially that `TTM_PL_SYSTEM` is under TTM control and therefore swapable unless the driver deliberately handles that behavior.
