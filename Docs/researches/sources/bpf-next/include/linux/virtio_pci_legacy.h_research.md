# Research: sources/bpf-next/include/linux/virtio_pci_legacy.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_pci_legacy.h`
Purpose: transport helpers for legacy virtio PCI devices. Important symbols: `virtio_pci_legacy_device`, feature/status/queue-vector/queue-size/address accessors, probe/remove. Dependencies: PCI, `virtio_pci.h`, mod devicetable. Integration role: encapsulates legacy BAR/ISR/common-IO interactions for old virtio PCI transport mode. Risks: legacy mode uses special IO mappings and 32-bit PFN queue addresses; feature helpers only expose low 64 bits and legacy semantics. Study notes: `ioaddr`/`isr` are explicit mapped regions, and queue enable is discoverable via transport helper rather than generic modern capability layout.
