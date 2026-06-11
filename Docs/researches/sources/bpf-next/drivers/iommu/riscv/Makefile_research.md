# Research: sources/bpf-next/drivers/iommu/riscv/Makefile

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/riscv/Makefile`
- Purpose: object composition for the RISC-V IOMMU driver family.
- Important symbols/configuration: always builds `iommu.o` and `iommu-platform.o`; conditionally builds `iommu-pci.o` under `CONFIG_RISCV_IOMMU_PCI`.
- Dependencies: reflects the architecture split between common core, platform transport, and optional PCI transport.
- Integration role: confirms `iommu.c` is the shared implementation layer and transport files only supply discovery/IRQ setup.
- Risks: none in logic; main value is showing which source files participate in every build.
