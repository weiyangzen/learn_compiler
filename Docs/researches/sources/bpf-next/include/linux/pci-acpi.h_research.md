# Research: sources/bpf-next/include/linux/pci-acpi.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-acpi.h`
Purpose: ACPI-facing PCI integration API for root bridge discovery, PM notifiers, resource probing, slot/hotplug helpers, and companion lookup hooks. Important symbols include `pci_acpi_add_*_notifier()`, `acpi_find_root_bridge_handle()`, `acpi_pci_root_info`, `acpi_pci_root_ops`, `acpi_pci_root_create()`, `_DSM` function IDs, and multiple `CONFIG_*` stubbed helpers. Dependencies are ACPI and PCI core types; integration role is the bridge between ACPI namespace/devices and PCI bus instantiation or policy features like EDR and slot enumeration. Risks/study notes: behavior is heavily config-gated, and some helpers distinguish virtual buses or root buses explicitly, so callers must not assume every `pci_bus` has a concrete bridge device.
