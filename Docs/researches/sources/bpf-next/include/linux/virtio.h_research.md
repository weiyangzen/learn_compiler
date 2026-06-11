# Research: sources/bpf-next/include/linux/virtio.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio.h`
Purpose: core runtime objects and APIs for virtio devices, virtqueues, and drivers. Important symbols: `struct virtqueue`, `struct virtio_device`, `struct virtio_driver`, queue buffer APIs, queue notification/callback control, device registration/reset/config-change helpers, DMA-map abstraction hooks. Dependencies: scatterlists, DMA mapping, device model, virtio feature infrastructure. Integration role: top-level contract used by all virtio transports and function drivers. Risks: callbacks and queue operations are heavily asynchronous; `virtio_device` packs feature state, queue lists, mapping tokens, and debug support; transport/device split is important to avoid wrong-layer assumptions. Study notes: `union virtio_map` abstracts either DMA device or VDUSE group, and queue-map helpers support transport-specific mapping implementations.
