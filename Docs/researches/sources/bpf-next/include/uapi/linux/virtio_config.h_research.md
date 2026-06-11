# Research: sources/bpf-next/include/uapi/linux/virtio_config.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_config.h`
- Purpose: common virtio transport-independent configuration/status and feature-bit definitions shared by all virtio devices.
- Important symbols: device status bits `VIRTIO_CONFIG_S_*`; reserved transport feature range `VIRTIO_TRANSPORT_F_START..END`; common feature bits like `VIRTIO_F_VERSION_1`, `VIRTIO_F_ACCESS_PLATFORM`, `VIRTIO_F_RING_PACKED`, `VIRTIO_F_IN_ORDER`, `VIRTIO_F_RING_RESET`, `VIRTIO_F_ADMIN_VQ`.
- Dependencies/integration: depends only on `linux/types.h`; almost every virtio UAPI header in this group includes it.
- Risks/study notes: several bits are legacy-conditional via `VIRTIO_CONFIG_NO_LEGACY`; `VIRTIO_F_ACCESS_PLATFORM` has reversed polarity compared with most features, which is easy to misuse when reading old code.
