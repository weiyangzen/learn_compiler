# Research: sources/bpf-next/drivers/acpi/pci_slot.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pci_slot.c`
Purpose: Enumerates ACPI-described PCI slots and registers `struct pci_slot` objects for user-visible slot naming.

Important symbols/configuration:
- `check_sta_before_sun` toggles a DMI-based quirk for evaluating `_STA` before `_SUN`.
- `struct acpi_pci_slot` wraps the created `pci_slot` and list node.
- Global `slot_list` prevents duplicate slot creation across PCI functions sharing a slot.

Dependencies/integration:
- Walks ACPI namespace below a bus bridge using `_ADR`, `_SUN`, optionally `_STA`.
- Creates slots with `pci_create_slot()` and destroys them with `pci_destroy_slot()`.
- DMI quirk table targets Fujitsu PRIMEQUEST systems.

Risks:
- Duplicate prevention keys only on `(bus, device)` and ignores function, intentionally coalescing multifunction slots.
- If `_ADR` or `_SUN` are absent/failing, the node is silently skipped.
- `check_slot()` allocates pathname buffers for debug logging; functional logic does not depend on them.

Study notes:
- Slot numbers come from `_SUN`, while PCI device numbers come from `_ADR >> 16`.
- Bus device reference is held with `get_device()` on registration and dropped on slot removal.
- This is pure enumeration glue, not hotplug control.
