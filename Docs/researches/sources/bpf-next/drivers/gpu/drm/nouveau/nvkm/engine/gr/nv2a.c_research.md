# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv2a.c

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv2a.c`
Purpose/integration: NV2A/Xbox-style variant of the NV20 GR path with its own instance layout. Important symbols: `nv2a_gr_chan_new()` allocating `0x36b0` bytes, fixed offset initialization loops, `nv2a_gr` function table, and `nv2a_gr_new()`. Dependencies: same NV20 shared lifecycle and init/intr/tile helpers. Risks/study notes: it is almost entirely a context image recipe; the `/*XXX: check!! */` comment on the state fill range highlights that at least one block is known to be uncertain.
