# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/engine.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/engine.h`
- Purpose: canonical engine index/type constants bridging MC, RM, and NV2080 naming schemes.
- Important symbols: `MC_ENGINE_IDX_*`, `RM_ENGINE_TYPE`, `NV2080_ENGINE_TYPE_*`, helper macros like `NV2080_ENGINE_TYPE_NVDEC(i)`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used directly by `r535_gsp_xlat_mc_engine_idx`, `r570_fifo_xlat_rm_engine_type`, and engine/channel allocation paths.
- Risks: enum order and numeric values are part of the ABI; visible r570 code references types beyond this r535 excerpt, so cross-generation header drift matters.
- Study notes: this header is the key lookup table for translating interrupt tables and per-engine RM metadata into nvkm engine instances.
