# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/engine.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/engine.h`
Generic engine base class. `struct nvkm_engine` extends `nvkm_subdev` with engine callbacks (`nvkm_engine_func`) covering lifecycle, reset, nonstall IRQ, tiling, channel-switch state, class enumeration, and FIFO-specific class creation. It integrates every engine implementation under a common constructor/refcount/reset interface. Study note: the split between `base`, `fifo`, `cclass`, and `sclass[]` is the main class-dispatch surface.
