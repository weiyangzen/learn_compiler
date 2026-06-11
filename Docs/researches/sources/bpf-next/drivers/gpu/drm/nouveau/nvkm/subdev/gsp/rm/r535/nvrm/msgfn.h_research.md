# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/msgfn.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/msgfn.h`
- Purpose: numeric IDs for asynchronous GSP event messages.
- Important symbols: `NV_VGPU_MSG_EVENT_*` enum values, including `GSP_INIT_DONE`, `POST_EVENT`, `RC_TRIGGERED`, `UCODE_LIBOS_PRINT`, `GSP_SEND_USER_SHARED_DATA`.
- Dependencies: none beyond macro scaffolding in the header itself.
- Integration role: `gsp.c` registers handlers against these IDs; `rpc.c` uses them when dispatching unsolicited notifications.
- Risks: IDs are wire protocol constants; silent mismatch would misroute or drop events.
- Study notes: event-space starts at `0x1000`, separate from RPC function numbers.
