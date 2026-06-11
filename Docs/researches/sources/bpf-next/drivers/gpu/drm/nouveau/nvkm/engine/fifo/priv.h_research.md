# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/priv.h

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/priv.h`
Private FIFO interface contract. `struct nvkm_fifo_func` defines the per-generation vtable for sizing, construction, init, interrupts, MMU-fault decode, runlist/runqueue/engine behavior, nonstall events, and user-visible channel/group classes; the rest of the header exports the shared helpers and cross-generation symbols. Integration role: every FIFO generation file fills one of these tables, while generic user-object and runlist code dispatches through it. Study note: understanding this header is the fastest way to map what each generation overrides versus inherits.
