# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/priv.h

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/priv.h`
Purpose/integration: shared NVDEC private types and constructor declaration. Important symbols: `struct nvkm_nvdec_func` with `flcn` and `sclass`, `struct nvkm_nvdec_fwif`, exported `gm107_nvdec_fwif[]`, and `nvkm_nvdec_new_()`. Study note: the `fwif` abstraction is the key integration point between firmware selection and falcon construction.
