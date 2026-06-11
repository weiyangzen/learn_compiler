# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/regsnv04.h

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/regsnv04.h`
Register and bitfield catalog for legacy PFIFO paths. It names interrupt bits, RAMHT/RAMFC pointers, cache/pusher/semaphore registers, RAMFC instance masks, and helper macros for cache entries and fetch modes. Integration role: the older FIFO code (`nv04`..`nv50`) relies on these symbolic addresses rather than open-coded constants. Risk/study note: several macros alias the same numeric offsets under different semantic names, reflecting PFIFO block evolution and making careful contextual reading necessary.
