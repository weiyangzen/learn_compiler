# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/client.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/client.h`
- Purpose: minimal extracted RM client-allocation ABI for root-client creation.
- Important symbols/config: `NV01_ROOT`, `NV_PROC_NAME_MAX_LENGTH`, and `NV0000_ALLOC_PARAMETERS` with strict field ordering (`hClient` must stay first).
- Dependencies: `nvrm/nvtypes.h` for NVIDIA scalar/handle typedefs and alignment macros.
- Integration role: used when Nouveau marshals RM allocation RPCs using 570-series header-compatible layouts.
- Risks: this is an excerpt, so any firmware/header drift in struct packing or maximum name length would break ABI compatibility.
- Study notes: `pOsPidInfo` is 8-byte aligned `NvP64`, showing these headers care about firmware-visible layout, not just C semantics.
