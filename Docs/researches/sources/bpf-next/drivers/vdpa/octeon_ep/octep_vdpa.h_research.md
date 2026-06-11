# Research: sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa.h

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa.h`
Shared Octeon EP vDPA header: defines PCI IDs, BAR/register constants for mailbox/capability access, readiness signatures, device-status enum, `struct octep_hw`, and the hardware-operation prototypes used by the unseen `.c` files. Integration role is similar to `ifcvf_base.h`: it packages virtio PCI common config pointers, notification metadata, IRQ arrays, and queue callback wiring for the driver implementation. Study notes: visible ABI-relevant pieces are the vendor capability format `struct octep_pci_vndr_data`, firmware/ready signatures, and the explicit split between mailbox BAR (`OCTEP_HW_MBOX_BAR`) and capability BAR (`OCTEP_HW_CAPS_BAR`).
