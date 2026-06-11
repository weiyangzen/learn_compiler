# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/priv.h

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/priv.h`
Internal clock-layer header defining `struct nvkm_clk_func` and constructor/prototype exports. It is the main polymorphic interface between `base.c` and generation-specific backends, so domain ordering and callback completeness matter here.
