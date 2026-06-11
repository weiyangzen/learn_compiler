# Research: sources/bpf-next/include/uapi/linux/virtio_pcidev.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_pcidev.h`
Purpose: message ABI for a virtual PCI device control channel over virtio. Core symbols are `enum virtio_pcidev_ops` and `struct virtio_pcidev_msg` with flexible `data[]`; operations cover config reads/writes, BAR MMIO, memset, INTx, MSI, and PME. Depends on `linux/types.h`; integration role is emulating PCI config/MMIO/interrupt operations across a virtio transport. Risk/study note: fields are native-endian except operation payload data often representing little-endian MMIO/config contents, so callers must not assume uniform byte order.
