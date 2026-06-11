# Research: sources/bpf-next/drivers/pci/controller/plda/Kconfig

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/plda/Kconfig`
- Purpose: Kconfig menu for PLDA-based host controllers.
- Important configuration: hidden `PCIE_PLDA_HOST` selects `IRQ_MSI_LIB`; user-visible drivers are `PCIE_MICROCHIP_HOST` and `PCIE_STARFIVE_HOST`, both depending on `PCI_MSI && OF`.
- Dependencies/integration: `PCIE_MICROCHIP_HOST` also selects `PCI_HOST_COMMON`; `PCIE_STARFIVE_HOST` is architecture-gated by `ARCH_STARFIVE || COMPILE_TEST`.
- Risks: because `PCIE_PLDA_HOST` is `bool` and not user-visible, build composition depends entirely on selected platform drivers.
- Study notes: this file defines the feature matrix for the shared PLDA host library in this directory.
