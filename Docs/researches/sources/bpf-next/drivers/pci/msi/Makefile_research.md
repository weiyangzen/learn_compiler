# Research: sources/bpf-next/drivers/pci/msi/Makefile

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/msi/Makefile`
- Purpose: build composition for PCI MSI support.
- Important symbols/config: `pcidev_msi.o` builds with `CONFIG_PCI`; `api.o`, `msi.o`, `irqdomain.o` require `CONFIG_PCI_MSI`; `legacy.o` is only for `CONFIG_PCI_MSI_ARCH_FALLBACKS`.
- Dependencies/integration/risk: the file documents layering: unconditional capability sanitization, core MSI/MSI-X logic, irqdomain support, plus optional legacy arch fallback path.
