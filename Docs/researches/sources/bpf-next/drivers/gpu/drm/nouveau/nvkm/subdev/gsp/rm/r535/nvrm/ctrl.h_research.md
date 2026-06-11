# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ctrl.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ctrl.h`
- Purpose: generic RM control RPC envelope.
- Important symbols: `rpc_gsp_rm_control_v03_00`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: wraps every control command built via `nvkm_gsp_rm_ctrl_get/push/rd/wr`.
- Risks: flexible-array ABI and command-number coupling; any struct-size mismatch propagates into all control paths.
- Study notes: conceptually parallel to `alloc.h`, but for control commands keyed by `cmd`.
