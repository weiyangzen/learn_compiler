# Research: sources/bpf-next/include/uapi/linux/virtio_pci.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_pci.h`
Purpose: virtio PCI transport ABI, covering legacy I/O layout, modern PCI capabilities, common config, and newer admin-command structures. Important symbols are legacy offsets (`VIRTIO_PCI_HOST_FEATURES`, `QUEUE_PFN`, etc.), capability IDs (`COMMON_CFG`, `NOTIFY_CFG`, `SHARED_MEMORY_CFG`, `VENDOR_CFG`), `struct virtio_pci_cap*`, `virtio_pci_common_cfg`, `virtio_pci_modern_common_cfg`, and extensive admin command structs/opcodes. Dependencies: `linux/types.h`, `linux/const.h`; integration role is transport discovery/configuration over PCI and device-part/admin management. Risks: legacy and modern ABI live together; comments explicitly warn against `sizeof` on `virtio_pci_modern_common_cfg`, and the admin protocol adds many flexible-array payloads that need careful bounds handling.
