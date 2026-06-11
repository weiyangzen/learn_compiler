# Research: sources/bpf-next/include/linux/virtio_pci_admin.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_pci_admin.h`
Purpose: declarations for virtio PCI admin commands, including legacy IO mediation and device-parts operations. Important symbols: legacy-IO helpers under `CONFIG_VIRTIO_PCI_ADMIN_LEGACY`, mode/object create/destroy, metadata get, parts get/set. Dependencies: PCI and scatterlists via includers. Integration role: administrative side-channel for virtio PCI devices beyond normal virtqueue/config-space paths. Risks: feature availability is split between legacy IO support and generic device-parts support; operations manipulate object IDs and scatterlists, so callers must honor admin protocol semantics defined elsewhere. Study notes: `virtio_pci_admin_has_dev_parts()` is the obvious capability gate before metadata/parts calls.
