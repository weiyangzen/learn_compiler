# Research: sources/bpf-next/drivers/pci/hotplug/Kconfig

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/hotplug/Kconfig`
- Purpose: Kconfig menu for PCI hotplug support and its platform/controller-specific subdrivers.
- Important symbols/config: top-level `HOTPLUG_PCI` defaults to `y` for `USB4`; notable options include `HOTPLUG_PCI_ACPI`, `HOTPLUG_PCI_PCIE` consumers in the Makefile, platform variants like `HOTPLUG_PCI_POWERNV`, `HOTPLUG_PCI_RPA`, `HOTPLUG_PCI_S390`, and extensions such as `HOTPLUG_PCI_ACPI_AMPERE_ALTRA`.
- Dependencies/integration: many entries are architecture- or firmware-gated (`X86`, `PCI_BIOS`, `ACPI`, `PPC_POWERNV`, `S390`, `HAVE_ARM_SMCCC_DISCOVERY`); help text also documents resulting module names for modular builds.
- Risks/study notes: `HOTPLUG_PCI_ACPI` depends on `HOTPLUG_PCI=y`, so it cannot be built as a module; link/driver behavior later in the tree depends heavily on these booleans, especially ACPI vs native hotplug precedence.
