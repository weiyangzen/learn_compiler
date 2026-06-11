# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/client.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/client.h`
- Purpose: RM root-client allocation ABI.
- Important symbols: `NV01_ROOT`, `NV0000_ALLOC_PARAMETERS`, `NV_PROC_NAME_MAX_LENGTH`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used directly by r570 client construction and likely by r535 client code outside this prompt.
- Risks: comment says `hClient` must remain first member, so layout is compatibility-critical.
- Study notes: process name support exists in the ABI, but visible constructors only set `processID`.
