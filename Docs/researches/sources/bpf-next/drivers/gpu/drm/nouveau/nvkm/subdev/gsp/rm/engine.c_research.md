# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/engine.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/engine.c`
- Purpose: generic NVKM engine/object wrappers for GSP RM-managed engines.
- Important symbols: `nvkm_rm_engine_obj_new()` allocates engine-class objects via per-engine RM APIs; `nvkm_rm_engine_ctor()` builds dynamic `nvkm_engine_func` class lists; `nvkm_rm_engine_new()` instantiates CE/GR/NVDEC/NVENC/NVJPG/OFA engines on the device.
- Dependencies/integration: depends on `struct nvkm_rm_gpu` class tables and RM API function groups.
- Risks/study notes: unsupported engine types silently return `-ENODEV`; GR uses a special path while others use per-engine alloc hooks.
