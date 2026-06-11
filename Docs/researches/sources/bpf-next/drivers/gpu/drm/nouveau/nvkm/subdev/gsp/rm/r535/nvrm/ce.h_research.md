# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ce.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ce.h`
- Purpose: ABI for copy-engine object allocation parameters.
- Important symbols: `NVC0B5_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: payload definition for CE allocation code not shown here.
- Risks: only two fields, so misuse is easy if caller assumes defaults that RM no longer accepts.
- Study notes: `engineType` likely maps to RM/NV2080 engine enums from `engine.h`.
