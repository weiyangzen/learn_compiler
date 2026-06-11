# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/base.c

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/base.c`
Purpose/integration: generic constructor for MSVLD engines. Important symbols: `nvkm_msvld_new_()` with fixed falcon base `0x084000`. Risk/study note: the entire family depends on the shared falcon framework and this base address.
