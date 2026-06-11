# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/ofa.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/ofa.h`
- Purpose: minimal allocation ABI for OFA engine objects.
- Important symbols/config: `NV_OFA_ALLOCATION_PARAMETERS` with `size`, `prohibitMultipleInstances`, and `engineInstance`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used directly by `r570_ofa_alloc()` to build RM allocation payloads.
- Risks: `prohibitMultipleInstances` exists in ABI but is not populated in current caller, so default-zero semantics matter.
- Study notes: the tiny struct makes `ofa.c` essentially a thin marshaling wrapper.
