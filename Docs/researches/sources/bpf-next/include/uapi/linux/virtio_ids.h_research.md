# Research: sources/bpf-next/include/uapi/linux/virtio_ids.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_ids.h`
Purpose: canonical virtio device ID registry. It defines stable IDs for transport/device matching, including `VIRTIO_ID_I2C_ADAPTER`, `VIRTIO_ID_SPI`, and transitional IDs in the `0x1000+` range. No structs, just numeric constants consumed across drivers, transports, and userspace tooling. Risk/study note: ID allocation is ABI; gaps and legacy transitional IDs must not be renumbered.
