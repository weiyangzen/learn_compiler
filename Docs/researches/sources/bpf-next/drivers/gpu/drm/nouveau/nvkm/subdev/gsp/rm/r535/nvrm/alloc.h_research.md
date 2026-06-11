# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/alloc.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/alloc.h`
- Purpose: defines RM RPC payloads for generic alloc/free operations.
- Important symbols: `rpc_gsp_rm_alloc_v03_00`, `NVOS00_PARAMETERS_v03_00`, `rpc_free_v03_00`.
- Dependencies: only `nvrm/nvtypes.h`; this is a pure ABI header.
- Integration role: shared wire format for `nvkm_gsp_rm_alloc_*` and free flows used throughout r535/r570 modules.
- Risks: flexible array `params[]` and versioned suffixes mean alignment and packing must stay exact.
- Study notes: `hClient/hParent/hObject/hClass/paramsSize` is the common allocation envelope around all engine-specific parameter structs.
