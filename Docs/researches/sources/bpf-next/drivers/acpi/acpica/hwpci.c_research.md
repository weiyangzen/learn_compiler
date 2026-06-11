# Research: sources/bpf-next/drivers/acpi/acpica/hwpci.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwpci.c`
- Purpose: derives a full PCI segment/bus/device/function tuple for a PCI config opregion by walking namespace ancestry from region to root bridge.
- Important symbols/config: temporary singly linked `struct acpi_pci_device` avoids recursion; `_ADR` supplies device/function, while PCI config header and primary/secondary bus-number registers identify bridges.
- Dependencies/integration: combines namespace traversal (`acpi_get_parent`, `acpi_get_type`) with AML numeric evaluation (`METHOD_NAME__ADR`) and OSL PCI config reads.
- Risks/study notes: non-`Device` ancestors and devices lacking `_ADR` are silently ignored. Bus number propagation depends on the prior node being identified as a bridge, so trace `is_bridge` carefully when debugging derived IDs.
