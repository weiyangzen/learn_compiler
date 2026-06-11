# Research: sources/bpf-next/drivers/pci/controller/mobiveil/Kconfig

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/mobiveil/Kconfig`
- Purpose: Build-time configuration menu for Mobiveil-based PCIe controller support.
- Important symbols/configuration: `PCIE_MOBIVEIL` is the common hidden base; `PCIE_MOBIVEIL_HOST` depends on `PCI_MSI`, selects `IRQ_MSI_LIB` and the common base. User-visible options are `PCIE_LAYERSCAPE_GEN4` and `PCIE_MOBIVEIL_PLAT`, each selecting `PCIE_MOBIVEIL_HOST`.
- Dependencies: Tied to `PCI`, `PCI_MSI`, OF for the platform driver, and architecture/compile-test guards.
- Integration role: Encodes that host-capable Mobiveil support is layered: common core, host layer, then platform/SoC drivers.
- Risks: Because `PCIE_MOBIVEIL` and `PCIE_MOBIVEIL_HOST` are bools without prompts, direct enablement happens only through selected front-end configs.
- Study notes: This tells you the Mobiveil subtree is host-only in the visible sources and MSI is mandatory.
