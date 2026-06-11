# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvenc.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/nvenc.c`
- Purpose: thin RM-backed NVENC engine wrapper.
- Important symbols: `nvkm_rm_nvenc_new()` mirrors the NVDEC pattern for `struct nvkm_nvenc`.
- Dependencies/integration: same role as NVDEC wrapper.
- Risks/study notes: same minimal surface and same dependency on class-table correctness.
