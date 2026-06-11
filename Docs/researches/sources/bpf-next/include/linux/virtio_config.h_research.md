# Research: sources/bpf-next/include/linux/virtio_config.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_config.h`
Purpose: transport configuration-ops contract plus extensive config/feature access helpers. Important symbols: `virtio_config_ops`, `virtio_map_ops`, `virtqueue_info`, feature test/set helpers, device-ready/reset/config-read/write macros and functions, SHM/affinity helpers. Dependencies: `virtio.h`, byteorder helpers, UAPI virtio config. Integration role: bridge between generic virtio drivers and specific transports (PCI/MMIO/etc.) for configuration space, queue discovery, reset, and DMA mapping. Risks: many operations may sleep; macros such as `virtio_cread` rely on exact member types and transport generation counters for consistency; feature-offer checking distinguishes driver-visible vs transport features. Study notes: `virtio_device_ready()` encodes subtle notification-ordering assumptions, and `virtio_has_dma_quirk()` intentionally inverts `VIRTIO_F_ACCESS_PLATFORM`.
