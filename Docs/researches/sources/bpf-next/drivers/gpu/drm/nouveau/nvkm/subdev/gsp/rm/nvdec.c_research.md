# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvdec.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvdec.c`
- Purpose: thin RM-backed NVDEC engine wrapper.
- Important symbols: `nvkm_rm_nvdec_new()` allocates `struct nvkm_nvdec` and delegates class wiring to `nvkm_rm_engine_ctor()`.
- Dependencies/integration: used by generic RM engine construction when NVDEC instances are discovered.
- Risks/study notes: minimal file; failures are almost entirely constructor/path issues.
