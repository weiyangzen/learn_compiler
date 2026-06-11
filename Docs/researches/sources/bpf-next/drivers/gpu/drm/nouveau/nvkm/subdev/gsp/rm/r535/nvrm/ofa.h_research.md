# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ofa.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ofa.h`
- Purpose: OFA allocation payload ABI.
- Important symbols: `NV_OFA_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used by `r535_ofa_alloc`.
- Risks: no instance field in this revision, so multi-instance generations need a newer ABI or external selection mechanism.
- Study notes: simpler than NVDEC/NVENC/NVJPG because only `size` and `prohibitMultipleInstances` are exposed.
