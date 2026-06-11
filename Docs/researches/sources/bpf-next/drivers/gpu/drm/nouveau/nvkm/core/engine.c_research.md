# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/engine.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/engine.c`
Purpose: common NVKM engine lifecycle wrapper around subdev init/fini/intr/info/reset hooks. Important symbols: `nvkm_engine_ctor/new_`, `nvkm_engine_reset`, `nvkm_engine_ref/unref`, static subdev callbacks. Dependencies/integration: generic engine scaffolding reused by concrete engines. Risks/study notes: tile programming happens during init for every FB tile region; disabled engines return `-ENODEV` from ctor based on config options.
