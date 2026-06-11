# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvenc.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvenc.h`
- Purpose: NVENC allocation payload ABI.
- Important symbols: `NV_MSENC_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: directly written by `r535_nvenc_alloc`.
- Risks: same thin ABI concerns as NVDEC.
- Study notes: comment still mentions MSENC, reflecting older naming.
