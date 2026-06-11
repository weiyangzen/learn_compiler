# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp89.c

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp89.c`
Purpose/integration: MCP89/GT21x-style wrapper over the `nv50` GR core with a slightly different class table and TLB flush hook. Important symbols: `mcp89_gr`, `mcp89_gr_new()`, `g84_gr_tlb_flush`, classes `GT214_COMPUTE` and `GT21A_TESLA`; dependencies are the same `nv50` helpers plus `g84_gr_tlb_flush`. Risk/study note: local differences are limited to object exposure and MMU/TLB behavior, so bugs here are likely class-selection or flush-path mismatches.
