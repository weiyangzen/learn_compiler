# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/engine.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/engine.h`
- Purpose: canonical engine-number mapping header for RM/GSP interaction.
- Important symbols/config: `MC_ENGINE_IDX_*` namespace, `RM_ENGINE_TYPE` enum, and `NV2080_ENGINE_TYPE_*` constants.
- Dependencies: `nvrm/nvtypes.h`; used by GSP, FIFO, and engine alloc paths.
- Integration role: converts between multiple engine-identification domains: MC interrupt indices, RM engine type enums, and NV2080 control-engine types.
- Risks: comments note a pending bug/workaround for `RM_ENGINE_TYPE_NVENC3`; alias-heavy definitions (`NVDEC`, `NVJPEG`, `OFA`) can hide off-by-one mistakes in translation code.
- Study notes: `r570_gsp_xlat_mc_engine_idx()` in `gsp.c` only covers a subset of the large space defined here.
