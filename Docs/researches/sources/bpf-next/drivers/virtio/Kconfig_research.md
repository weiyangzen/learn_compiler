# Research: sources/bpf-next/drivers/virtio/Kconfig

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/Kconfig`
- Purpose: build-time configuration menu for the virtio core and a set of virtio transport/device drivers.
- Important symbols/configuration: `VIRTIO`, `VIRTIO_PCI`, `VIRTIO_MMIO`, `VIRTIO_BALLOON`, `VIRTIO_INPUT`, `VIRTIO_MEM`, `VIRTIO_DMA_SHARED_BUFFER`, `VIRTIO_DEBUG`, `VIRTIO_RTC`, and related suboptions like `VIRTIO_PCI_LEGACY`, `VIRTIO_RTC_PTP`, `VIRTIO_HARDEN_NOTIFICATION`.
- Dependencies: selects core pieces (`VIRTIO`, `VIRTIO_PCI_LIB`, `BALLOON`, `PAGE_REPORTING`) and constrains architecture/subsystem prerequisites.
- Integration role: controls which source files in `drivers/virtio` build and which protocol/feature paths are compiled in.
- Risks: some options alter behavior substantially rather than merely enabling code, e.g. `VIRTIO_HARDEN_NOTIFICATION` changes reset/notification safety semantics and is marked experimental/broken; `VIRTIO_PCI_LEGACY` preserves transitional-device support.
- Study notes: this subset mixes transport options, core debug knobs, and individual virtio device drivers, with RTC having nested feature exposure options.
