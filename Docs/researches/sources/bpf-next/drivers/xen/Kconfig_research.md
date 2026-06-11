# Research: sources/bpf-next/drivers/xen/Kconfig

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/Kconfig`
- Purpose: build-time feature matrix for Xen drivers and subsystems under `drivers/xen/`.
- Important symbols/config: enables ballooning, xenfs, grant devices, PCI backends, ACPI/EFI helpers, virtio-on-Xen, memory hotplug limits, scrub-pages default, and many backend/frontend modules. Relevant to visible sources: `XEN_BALLOON*`, `XEN_ACPI`, `XEN_EFI`, `XEN_DEV_EVTCHN`, `XEN_AUTO_XLATE`, `XEN_PRIVCMD`, `XEN_VIRTIO`.
- Dependencies/integration: Makefile object selection follows these symbols closely; some options `select` helper configs (`SWIOTLB`, `IOMMU_API`, `XEN_PCI_STUB`).
- Risks: many symbols are default-enabled under Xen, so behavior can differ strongly between Dom0, PV, PVHVM, ARM, and x86; help text documents operational assumptions such as memory hotplug workflow.
- Study notes: use this file to map which of the later Xen source files can actually build and in which guest/host roles.
