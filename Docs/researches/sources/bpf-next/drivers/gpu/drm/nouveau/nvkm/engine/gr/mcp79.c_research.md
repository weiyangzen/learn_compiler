# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp79.c

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp79.c`
Purpose/integration: minimal MCP79 GR engine wrapper that reuses shared `nv50` generation logic and only specializes the supported object classes. Important symbols: static `mcp79_gr` `nvkm_gr_func`, `mcp79_gr_new()`, classes `NV_NULL_CLASS`, `NV50_TWOD`, `NV50_MEMORY_TO_MEMORY_FORMAT`, `NV50_COMPUTE`, `GT200_TESLA`; dependencies are `nv50_gr_init/intr/chan_new/units` from `nv50.h`. Risk/study note: almost all behavior lives in shared `nv50` code, so this file is mainly a chipset/class-map selector.
