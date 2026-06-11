# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/base.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/base.c`
Generic GR engine wrapper exposing FIFO-facing hooks. `nvkm_gr_ctxsw_*()` helpers forward context-switch control to the active GR impl, `nvkm_gr_chsw_load()` feeds FIFO engine-status interpretation, and the static `nvkm_gr` engine func table wires GR object classes into FIFO child-object creation. Integration role: this is the GR side of the FIFO/engine contract, especially for `engine->func->fifo.sclass`, `fifo.cclass`, and `chsw_load`. Study note: GK104/GV100 engine-status logic explicitly depends on `chsw_load()`.
