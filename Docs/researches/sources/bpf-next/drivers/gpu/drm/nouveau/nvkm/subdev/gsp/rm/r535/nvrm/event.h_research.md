# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/event.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/event.h`
- Purpose: RM event object and event-notification ABI.
- Important symbols: `NV01_EVENT_KERNEL_CALLBACK_EX`, `NV0005_ALLOC_PARAMETERS`, `NV2080_CTRL_CMD_EVENT_SET_NOTIFICATION`, `rpc_post_event_v17_00`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: `r535_gsp_msg_post_event` decodes `rpc_post_event_v17_00` and dispatches into per-client event lists.
- Risks: flexible `eventData[]` payload and size checks are safety-critical; handle matching must stay consistent with the client/event object tree.
- Study notes: ties asynchronous RM-originated events back into host-side `idr`-managed clients.
