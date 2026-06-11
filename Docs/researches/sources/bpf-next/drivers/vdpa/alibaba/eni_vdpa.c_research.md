# Research: sources/bpf-next/drivers/vdpa/alibaba/eni_vdpa.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/alibaba/eni_vdpa.c`
Alibaba ENI vDPA bridge over legacy virtio-pci: defines `struct eni_vdpa`/`eni_vring`, implements a full `vdpa_config_ops`, probes a `virtio_pci_legacy_device`, and registers a vDPA device on matching PCI IDs. Key behaviors are forced `VIRTIO_F_ACCESS_PLATFORM` and `VIRTIO_F_ORDER_PLATFORM`, IRQ setup only when `DRIVER_OK` transitions on, queue count derivation from `virtio_net_config`, and direct register-based config/notify access through `vp_legacy_*`. Risks: this is tightly constrained by legacy virtio-pci semantics, queue size/state changes are mostly unsupported or emulated, and `set_vq_address()` only programs the legacy PFN-style descriptor base.
