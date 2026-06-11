# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gr.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gr.h`
- Purpose: GR-specific control ABI for context-buffer info and buffer IDs.
- Important symbols: `NV2080_CTRL_CMD_INTERNAL_STATIC_KGR_GET_CONTEXT_BUFFERS_INFO`, `NV2080_CTRL_INTERNAL_ENGINE_CONTEXT_BUFFER_INFO`, `NV2080_CTRL_GPU_PROMOTE_CTX_BUFFER_ID_*`.
- Dependencies: `nvrm/nvtypes.h`, then `fifo.h`.
- Integration role: used by `r570/gr.c` to fetch context-buffer sizing and zcull-related context storage.
- Risks: engine-context array indexes must match RM-defined engine IDs exactly.
- Study notes: this header is mostly metadata, not behavior; it tells host code how much memory to allocate/promote for GR state.
