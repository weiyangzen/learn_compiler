# Research: sources/bpf-next/drivers/virtio/Makefile

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/Makefile`
- Purpose: object composition for the virtio subtree.
- Important symbols/configuration: maps Kconfig symbols to objects, especially composite modules `virtio_pci` and `virtio_rtc`.
- Dependencies: mirrors `Kconfig` names exactly, with conditional object lists like `virtio_pci-$(CONFIG_VIRTIO_PCI_LEGACY)` and `virtio_rtc-$(CONFIG_VIRTIO_RTC_PTP)`.
- Integration role: documents which implementation files form each module and shows that `virtio.o` plus `virtio_ring.o` are the base core when `CONFIG_VIRTIO` is enabled.
- Risks: none in logic, but build composition matters for reading call paths; e.g. enabling `VIRTIO_DEBUG` pulls in `virtio_debug.o`, which affects runtime feature filtering.
- Study notes: `virtio_anchor.o` is split from `virtio.o`, which matches the restricted-memory-access indirection seen in the core.
