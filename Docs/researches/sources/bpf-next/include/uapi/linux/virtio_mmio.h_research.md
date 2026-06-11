# Research: sources/bpf-next/include/uapi/linux/virtio_mmio.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_mmio.h`
Purpose: register map for the virtio MMIO transport. Important symbols are register offsets (`VIRTIO_MMIO_MAGIC_VALUE` through `VIRTIO_MMIO_CONFIG`), legacy-only guards (`VIRTIO_MMIO_NO_LEGACY`), shared-memory region registers, and interrupt bits `VIRTIO_MMIO_INT_*`. No structs; integration role is platform/SoC transport programming model for device discovery, feature negotiation, queue setup, and config access. Risk/study note: legacy vs modern register subsets are compile-time gated and must match device version expectations.
