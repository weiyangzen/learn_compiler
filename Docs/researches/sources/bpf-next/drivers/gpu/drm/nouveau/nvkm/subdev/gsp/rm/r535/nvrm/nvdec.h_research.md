# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvdec.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvdec.h`
- Purpose: NVDEC allocation payload ABI.
- Important symbols: `NV_BSP_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: directly written by `r535_nvdec_alloc`.
- Risks: fixed field order; `engineInstance` selects hardware instance and must align with RM engine numbering.
- Study notes: `prohibitMultipleInstances` exists but visible code leaves it unset.
