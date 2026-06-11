# Research: sources/bpf-next/drivers/iommu/riscv/iommu-pci.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/riscv/iommu-pci.c`
- Purpose: PCI transport driver for RISC-V IOMMU devices.
- Important symbols: `riscv_iommu_pci_probe/remove/shutdown`, PCI IDs for QEMU Red Hat and Rivos hardware, and `builtin_pci_driver`.
- Dependencies: PCI managed resource helpers (`pcim_*`), MSI allocation, common core interfaces in `iommu.h`, and register definitions from `iommu-bits.h`.
- Integration role: performs PCI-specific BAR validation/mapping, IRQ vector allocation, interrupt-mode sanity checks, then hands off to `riscv_iommu_init()`.
- Risks: probe hard-requires MSI-capable interrupt generation (`IGS_MSI` or `IGS_BOTH`) and will not fall back to wire-signaled mode; `iommu->fctl` is locally toggled to clear `FCTL_WSI`, so the core assumes the transport established the final interrupt policy correctly.
- Study notes: the driver stores virqs with `msi_get_virq(dev, vec)` rather than using PCI IRQ helpers later; shutdown only disables translation, while full queue/sysfs teardown happens in remove.
