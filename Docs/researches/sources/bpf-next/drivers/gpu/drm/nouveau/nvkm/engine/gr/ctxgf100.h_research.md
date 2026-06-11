# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf100.h

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf100.h`
Declaration hub for the GR context-generation subsystem. `struct gf100_grctx_func` enumerates every overridable stage of context creation: MMIO packs, indirect command packs, buffer sizing/filling, floorsweeping, and misc register fixups; the header also exports all per-generation vtables and many register-pack arrays. Integration role: the FIFO engine-context code never touches these details directly, but its `ctor/bind` paths assume these GR context objects and layouts exist. Study note: this header is the map for understanding how `ctxgf100.c`, `ctxgf104.c`, and later `ctx*` files specialize one shared pipeline.
