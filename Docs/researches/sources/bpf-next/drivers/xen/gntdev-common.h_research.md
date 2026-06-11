# Research: sources/bpf-next/drivers/xen/gntdev-common.h

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/gntdev-common.h`
Purpose: shared type definitions for the grant-mapping device and its dma-buf extension.

Important symbols/configuration:
- `struct gntdev_priv` holds per-file map lists, map lock, copy-batch pool, optional DMA allocation device, and optional dma-buf private state.
- `struct gntdev_grant_map` is the core mapping object: grant descriptors, map/unmap ops, pages, notifier state, users/live-grants counters, and optional DMA-backed allocation metadata.
- `struct gntdev_unmap_notify` stores clear-byte/send-event teardown behavior.

Dependencies:
- Linux MM/VMA/MMU notifier types.
- Xen grant-table op structures and event-channel types.

Integration role:
- Shared ABI between `gntdev.c` and `gntdev-dmabuf.c`.
- Encodes the state machine for both imported grant mappings and exported DMA-backed grant memory.

Risks:
- `struct gntdev_grant_map` is large and multi-purpose; fields are conditionally valid depending on PV/HVM and DMA modes.
- `being_removed` and `live_grants` indicate unmap concurrency is a first-class concern.

Study notes:
- Treat this header as the schema for `gntdev.c`; nearly every major function mutates `gntdev_grant_map`.
