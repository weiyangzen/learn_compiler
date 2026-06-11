# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/rpcfn.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/rpcfn.h`
- Purpose: numeric IDs for synchronous RPC function calls between host and GSP-RM.
- Important symbols: `NV_VGPU_MSG_FUNCTION_*` enum, including alloc/control/system-info/registry/continuation and many CTRL helper IDs.
- Dependencies: none beyond header macro scaffolding.
- Integration role: `gsp.c` and `rpc.c` use these IDs to construct and split RPCs; alloc/control helpers rely on them indirectly.
- Risks: large, protocol-visible enum space with deprecated holes and shared RM/UVM IDs; continuation record handling in `rpc.c` depends on exact constant values.
- Study notes: function `70+` range is especially relevant here (`UPDATE_BAR_PDE`, `GSP_SET_SYSTEM_INFO`, `SET_REGISTRY`, `GSP_RM_CONTROL`, `GSP_RM_ALLOC`).
