# Research: sources/bpf-next/drivers/parisc/Kconfig

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/Kconfig`
- Purpose: Kconfig definitions for PA-RISC bus support and platform-specific drivers.
- Important symbols/config: bus-side options include `GSC`, `HPPB`, `IOMMU_CCIO`, `GSC_LASI`, `GSC_WAX`, `ISA`, `GSC_DINO`, `PCI_LBA`; driver-side options include `SUPERIO`, `CHASSIS_LCD_LED`, `PDC_CHASSIS`, `PDC_CHASSIS_WARN`, `PDC_STABLE`. `IOSAPIC` and `IOMMU_SBA` are hidden bools defaulting from `PCI_LBA`.
- Dependencies: several symbols gate each other, e.g. `HPPB`/`IOMMU_CCIO`/`GSC_LASI`/`GSC_WAX` depend on `GSC`, `GSC_DINO` depends on `PCI && GSC`, `SUPERIO` depends on `PCI_LBA`.
- Integration role: this file controls which PA-RISC bus adapters, DMA/IOMMU implementations, and chassis/support drivers build into the kernel.
- Risks: hidden defaults (`IOSAPIC`, `IOMMU_SBA`) can make code compile unexpectedly from `PCI_LBA`; some help text implies broad “say Y” defaults, so runtime combinations likely matter more than user intent.
- Study notes: map these symbols directly to objects in `Makefile`; most source files in this subset are conditionally built by these options.
