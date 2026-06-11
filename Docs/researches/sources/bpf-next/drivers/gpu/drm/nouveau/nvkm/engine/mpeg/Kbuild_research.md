# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/Kbuild

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/Kbuild`
Purpose/integration: build manifest for the PMPEG engine directory. Important configuration: includes `nv31.o`, `nv40.o`, `nv44.o`, `nv50.o`, and `g84.o`, which shows the engine is generation-split rather than fully shared. Study note: use this file to see which source files are actually linked into `nvkm-y`.
