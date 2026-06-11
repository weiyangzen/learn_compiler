# Research: sources/bpf-next/drivers/pci/controller/mobiveil/Makefile

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/mobiveil/Makefile`
- Purpose: Object composition for the Mobiveil PCIe controller subtree.
- Important symbols/configuration: `pcie-mobiveil.o` builds with `CONFIG_PCIE_MOBIVEIL`; `pcie-mobiveil-host.o` with `CONFIG_PCIE_MOBIVEIL_HOST`; platform front-ends are `pcie-mobiveil-plat.o` and `pcie-layerscape-gen4.o`.
- Dependencies: Mirrors the Kconfig layering exactly.
- Integration role: Confirms the Layerscape Gen4 driver is a thin SoC-specific front-end atop the shared Mobiveil core/host objects.
- Risks: None in isolation.
- Study notes: Useful for locating which generic Mobiveil objects a platform driver expects to link against.
