# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/Kbuild

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/Kbuild`
Purpose/integration: build manifest for the `mspdec` video decode falcon engine. Important configuration: includes `base.o`, `g98.o`, `gt215.o`, `gf100.o`, and `gk104.o`, showing a shared base constructor plus small generation wrappers. Study note: use this to map which generations are implemented in the visible subset.
