# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/Kbuild

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/Kbuild`
Purpose/integration: build manifest for modern `nvdec`. Important configuration: includes `base.o`, `gm107.o`, `tu102.o`, and `ga102.o`. Study note: the subset shows a generic base plus two “no firmware” generation families and a Turing wrapper reusing Maxwell-era firmware interface data.
