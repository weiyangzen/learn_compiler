# Research: sources/bpf-next/drivers/sh/maple/maple.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/maple/maple.c`
- Purpose: Dreamcast Maple bus core implementing DMA queue construction, device discovery/hotplug polling, bus/driver registration, and interrupt-driven completion processing.
- Key symbols/config: workqueue handlers `maple_dma_handler()` / `maple_vblank_handler()`, queues `maple_waitq`/`maple_sentq`, packet API `maple_add_packet()`, discovery helpers `maple_attach_driver()`/`maple_response_*()`, and subsystem init `maple_bus_init()`.
- Dependencies/integration: uses SH/Dreamcast MMIO/DMA/interrupt machinery, a custom `maple_bus_type`, and per-device command buffers/receive buffers allocated from a slab cache.
- Risks: many globals and state flags (`started`, `scanning`, `fullscan`, `checked[]`, `empty[]`) drive discovery; DMA buffer management is manual; device hotplug logic mixes polling, interrupts, and workqueues; error handling is pragmatic rather than minimal.
- Study notes: the core loop is `queue packets -> build DMA block -> start DMA -> IRQ/workqueue completion -> interpret Maple response -> attach/detach/reschedule`.
