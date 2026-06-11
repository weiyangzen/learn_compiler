# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/priv.h

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/priv.h`
Purpose/integration: shared private header for MSPDEC wrappers. Important symbols: `nvkm_mspdec_new_()`, `g98_mspdec_init()`, and `gf100_mspdec_init()`. Study note: this header makes the wrapper pattern obvious: fixed constructor plus reused init routines.
