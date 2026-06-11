# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf100.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf100.c`
Core Fermi GR context-generation implementation. It contains large register-init packs (`gf100_grctx_pack_*`), patch helpers for bundle/pagepool/attrib buffers, floorsweep/ROP/alpha-beta programming, and `gf100_grctx_generate()` which allocates temporary context memory, binds it, drives FECS or direct GR save/load, and snapshots the generated context image. Dependencies include FIFO-facing context binding (`engine/fifo.h`), MC/FB/timer helpers, and many GR-internal helpers/macros from `ctxgf100.h`. Risks/study notes: this is register-dense firmware-adjacent code with many magic values and multiple execution modes (firmware vs non-firmware); FIFO engine-context constructors/binders ultimately rely on the objects produced here.
