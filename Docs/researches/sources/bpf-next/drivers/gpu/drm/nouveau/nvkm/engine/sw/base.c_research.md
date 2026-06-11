# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/base.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/base.c`
Core SW-engine dispatch layer: `nvkm_sw_mthd()` finds the FIFO channel, forwards methods to `nvkm_sw_chan_mthd()`, and moves the channel to the list head for simple MRU behavior; `nvkm_sw_oclass_get/new` expose per-channel software classes through FIFO object creation. Dependencies are FIFO channels, engine locking, and generation-specific `nvkm_sw_func`; risks are linear channel lookup and list mutation under the engine spinlock.
