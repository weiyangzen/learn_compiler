# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/base.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/base.c`
Purpose: common display-engine lifecycle, vblank event plumbing, engine class exposure, output/IOR/head list teardown, and workqueue-backed supervisor setup. Important symbols: `nvkm_disp_vblank_func`, `nvkm_disp_vblank()`, `nvkm_disp_class_get()`, `nvkm_disp_init/fini/oneinit/dtor()`, `nvkm_disp_new_()`. Dependencies/integration: ties `head`, `ior`, `outp`, RAMHT, GPU object, and event subsystems into a single `nvkm_disp`; per-generation files supply `nvkm_disp_func`. Risks/study notes: init/fini ordering matters because outputs initialize before engine init and IORs are powered after; destructor assumes list ownership for heads/IORs/outputs/connectors.
