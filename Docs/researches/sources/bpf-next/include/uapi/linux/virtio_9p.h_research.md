# Research: sources/bpf-next/include/uapi/linux/virtio_9p.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_9p.h`
- Purpose: minimal virtio-9p device configuration ABI.
- Important symbols: feature bit `VIRTIO_9P_MOUNT_TAG` and packed config struct `virtio_9p_config` with `tag_len` plus flexible `tag[]`.
- Dependencies/integration: depends on `linux/virtio_types.h`, `virtio_ids.h`, and `virtio_config.h`; intended for virtio transport/device negotiation rather than ioctl use.
- Risks/study notes: `tag[]` is not NUL-terminated, so consumers must honor `tag_len`; endianness-sensitive fields use virtio-specific integer types.
