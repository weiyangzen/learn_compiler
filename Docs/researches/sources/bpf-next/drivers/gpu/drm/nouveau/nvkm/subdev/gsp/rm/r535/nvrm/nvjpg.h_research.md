# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvjpg.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvjpg.h`
- Purpose: NVJPG allocation payload ABI.
- Important symbols: `NV_NVJPG_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: directly written by `r535_nvjpg_alloc`.
- Risks: instance numbering must stay aligned with `engine.h`.
- Study notes: same schema style as NVDEC/NVENC/OFA.
