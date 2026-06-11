# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/debug.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/debug.h`
Simple debug-level enum-like constants from `NV_DBG_FATAL` through `NV_DBG_SPAM`. This file is dependency glue for all logging macros in NVKM/NVIF headers; changing values would alter logging thresholds globally. Study note: many later macros compare `debug >= NV_DBG_*`, so ordering is semantically significant.
