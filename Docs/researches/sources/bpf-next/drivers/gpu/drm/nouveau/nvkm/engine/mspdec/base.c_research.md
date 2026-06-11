# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/base.c

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/base.c`
Purpose/integration: generic constructor for MSPDEC engines. Important symbols: `nvkm_mspdec_new_()` and its fixed MMIO/falcon base `0x085000`, delegating the real behavior to `nvkm_falcon_new_()`. Risk/study note: all generation files here are thin wrappers over this fixed-address falcon shell.
