# Research: sources/bpf-next/drivers/iommu/riscv/iommu-platform.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/riscv/iommu-platform.c`
- Purpose: platform/ACPI transport driver for non-PCI RISC-V IOMMU devices, including MSI-table programming support.
- Important symbols: `riscv_iommu_write_msi_msg`, `riscv_iommu_platform_probe/remove/shutdown`, OF match `"riscv,iommu"`, ACPI match `"RSCV0004"`.
- Dependencies: OF IRQ/MSI helpers, ACPI IMSIC lookup, platform MSI allocation APIs, and common core initialization in `riscv_iommu_init()`.
- Integration role: chooses between MSI and WSI based on hardware capability bits and available firmware interrupt domains, then populates `iommu->irqs[]` for the common core.
- Risks: MSI path masks unsupported MSI address bits and logs only once before truncating the address; fallback logic is asymmetric, since pure-MSI hardware errors out when MSI domain setup fails, while `IGS_BOTH` falls through to WSI.
- Study notes: `fctl.WSI` is treated as the mode selector bit and is actively flipped to match the chosen transport interrupt scheme.
