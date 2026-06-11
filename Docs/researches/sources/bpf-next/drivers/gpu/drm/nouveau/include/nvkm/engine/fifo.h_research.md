# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/fifo.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/fifo.h`
FIFO/channel core definitions. `struct nvkm_chan` captures per-channel GPU objects, VMM, userd, RAMFC/cache/engine objects, notifier state, RM/GSP objects, and blocking/error flags; `struct nvkm_fifo` owns runlists, channel IDs, nonstall event/inth, timeouts, BAR1 userd, and synchronization primitives. Integration role is central command submission scheduling. Risks are channel lifetime, interrupt races, and interactions with MMU/fault/scheduler code.
