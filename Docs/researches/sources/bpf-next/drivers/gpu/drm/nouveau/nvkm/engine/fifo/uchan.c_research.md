# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/uchan.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/uchan.c`
Primary userspace channel object implementation. It handles channel events (`NON_STALL_INTR`, `KILLED`), per-engine child object creation through `nvkm_uchan_object_new()`, lazy engine-context bind/unbind reference counting, BAR/IO mapping of `userd`, and the top-level `nvkm_uchan_new()` path that resolves VMM/ctxdma/userd handles and returns `chid`, `token`, aperture, and instance address. Dependencies span FIFO/runlist/engine lookup, DMA objects, VMM, OPROXY, and channel-context machinery. Risks/study notes: object lifetime is subtle because engine objects may live under channel contexts rather than the channel object directly, and error handling depends on generation-specific `doorbell_handle`, `bind/unbind`, and `ramht_add/del` hooks.
