# Research: sources/bpf-next/drivers/iommu/riscv/Kconfig

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/riscv/Kconfig`
- Purpose: build-time enablement for the RISC-V IOMMU subsystem and its PCI transport.
- Important symbols/configuration: `CONFIG_RISCV_IOMMU` depends on `GENERIC_MSI_IRQ` and `(RISCV || COMPILE_TEST) && 64BIT`; selects `IOMMU_API`, `GENERIC_PT`, `IOMMU_PT`, and `IOMMU_PT_RISCV64`. `CONFIG_RISCV_IOMMU_PCI` is `def_bool y` when `RISCV_IOMMU && PCI_MSI`.
- Dependencies: generic IOMMU page-table framework is mandatory, not optional.
- Integration role: ties the driver to the generic page-table backend used by `iommu.c`; PCI support is compiled automatically when MSI-capable PCI is present.
- Risks: base config defaults to `y` on RISC-V, so broken firmware or partial platform enablement could expose the driver broadly unless runtime probing is strict.
- Study notes: the PCI transport requires MSI specifically; wired interrupts are handled only by the platform driver path.
