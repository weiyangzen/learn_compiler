# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/base.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/base.c`
Core FIFO engine framework: class dispatch for channel groups/channels, lifecycle (`oneinit/init/fini`), runqueue/runlist construction, interrupt registration, non-stall event setup, BAR1 USERD allocation, and `NV_DEVICE_HOST_*` info queries. Important symbols are `nvkm_fifo_new_()`, `nvkm_fifo_oneinit()`, `nvkm_fifo_init()`, and the function-table hooks in `struct nvkm_fifo_func`. Dependencies are extensive: runl/runq/chid/channel, BAR/MMU/MC, NVIF class methods. Risks center on complex initialization order and optional hook combinations; this is the architectural hub for FIFO scheduling.
