# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_res_cursor.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_res_cursor.h`
- Purpose: header-only cursor abstraction for iterating resource layouts across VRAM buddy blocks, scatterlists, or `drm_pagemap_addr` arrays.
- Important symbols: `struct xe_res_cursor`, `xe_res_first*()` initializers, `xe_res_next()`, `xe_res_dma()`, `xe_res_is_vram()`.
- Dependencies/integration: ties TTM resources, Xe VRAM manager buddy blocks, SG lists, and SVM DMA-address arrays into one walk API.
- Risks: heavy reliance on invariants (`start + size <= res->size`, page alignment for DMA arrays, non-null SG/DMA sources). Fallback path treats unknown memory as `XE_PL_TT`.
- Study notes: useful for copy/migration/map code that needs normalized segment walking.
