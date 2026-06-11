# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/alloc.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/alloc.c`
- Purpose: RPC marshalling for RM object allocation and free.
- Important symbols: `r535_gsp_rpc_rm_alloc_get/push/done`, `r535_gsp_rpc_rm_free`, and exported `r535_alloc` API; uses RPC functions `NV_VGPU_MSG_FUNCTION_GSP_RM_ALLOC` and `FREE`.
- Dependencies/integration: foundational transport used by nearly every higher-level RM object constructor.
- Risks/study notes: RPC status translation is opaque here; `-EAGAIN`/`-EBUSY` are treated specially while other statuses are only logged.
