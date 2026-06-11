# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ctrl.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ctrl.c`
- Purpose: RPC marshalling for RM control commands.
- Important symbols: `r535_gsp_rpc_rm_ctrl_get/push/done` and exported `r535_ctrl`; uses `NV_VGPU_MSG_FUNCTION_GSP_RM_CONTROL`.
- Dependencies/integration: this is the generic control-plane transport used heavily by display, FIFO, GR, and device-event code.
- Risks/study notes: reply-buffer ownership is manual; callers must pair `get/push/done` correctly or leak buffers.
