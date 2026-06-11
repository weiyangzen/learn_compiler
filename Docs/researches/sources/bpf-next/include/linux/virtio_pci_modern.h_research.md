# Research: sources/bpf-next/include/linux/virtio_pci_modern.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_pci_modern.h`
Purpose: transport helpers for modern virtio PCI capability-based devices. Important symbols: `virtio_pci_modern_device`, type-safe `vp_io*` accessors, extended-feature getters/setters, status/vector/queue config helpers, notify mapping, probe/remove, admin virtqueue helpers. Dependencies: PCI, `virtio_config.h`, `virtio_pci.h`. Integration role: common implementation surface for modern virtio PCI transport drivers. Risks: correct natural-width MMIO access is a spec requirement and enforced by typed helpers; capability lengths/bars/notify offsets are tracked explicitly and must be validated. Study notes: `notify_offset_multiplier` and optional `notify_map_cap` govern per-queue notification mapping; feature handling natively supports the full feature array.
