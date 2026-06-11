# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/Kbuild

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/Kbuild`
Build manifest for GR engine sources. It lists all compiled GR implementations and per-generation context-generation files, including the `ctx*` sources that FIFO engine-context binding depends on. Integration role: confirms that the FIFO files in this work item interact with a large compiled GR matrix rather than one monolithic GR backend. Study note: useful for identifying which `ctx*.c` variants exist when tracing `engn->func->ctor/bind` paths into GR.
