# Research: sources/bpf-next/drivers/uio/Kconfig

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/uio/Kconfig`
- Purpose: build-time menu for the UIO subsystem and individual userspace-I/O drivers.
- Important symbols/config: `menuconfig UIO` gates the subsystem; each `config UIO_*` defines a concrete driver, dependencies, and user-facing module name/help text.
- Dependencies: standard Kconfig symbols like `PCI`, `HAS_DMA`, `FPGA_DFL`, `IOMMU_SVA`, `HYPERV_VMBUS`.
- Integration role: controls which objects from `drivers/uio/Makefile` are built and documents intended userspace pairing for many drivers.
- Risks: some drivers depend on external userspace tooling not enforced by Kconfig; `UIO_PCI_GENERIC_SVA` adds security/behavior implications by exposing SVA-capable PCI devices to userspace.
- Study notes: use to understand feature surface and which drivers are generic glue versus device-specific.
