# Research: sources/bpf-next/drivers/acpi/pci_irq.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/pci_irq.c`
- Purpose: ACPI PCI interrupt routing support that parses `_PRT`, applies DMI quirks, optionally reroutes boot interrupts, resolves link devices or static GSIs, and enables/disables managed PCI IRQs.
- Important symbols/config: `struct acpi_prt_entry`, `acpi_pci_irq_lookup()`, `acpi_pci_irq_enable()`, `acpi_pci_irq_disable()`, `_PRT` walkers `acpi_pci_irq_find_prt_entry()` / `acpi_pci_irq_check_entry()`, and the `prt_quirks[]` table.
- Dependencies/integration, risks, study notes: depends on ACPI namespace/link-device services, PCI swizzling, GSI registration, and ISA fallback paths; key risks are firmware-generated bad `_PRT` data, bridge-derived routing ambiguity, and in-place quirk rewriting of `prt->source` strings guarded only by length checks.
