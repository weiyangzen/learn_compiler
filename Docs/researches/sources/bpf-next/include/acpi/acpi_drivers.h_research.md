# Research: sources/bpf-next/include/acpi/acpi_drivers.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpi_drivers.h`
- Purpose: Linux ACPI driver-side helper header for standard fabricated HIDs and a narrow set of ACPI-driver-facing hooks, especially PCI/link and dock support.
- Important symbols: Linux-specific HIDs like `ACPI_POWER_HID`, `ACPI_BUTTON_HID_POWERF`, `ACPI_ECDT_HID`; fixed event translation value `ACPI_FIXED_HARDWARE_EVENT`; PCI-related helpers `acpi_pci_link_allocate_irq`, `acpi_get_pci_dev`, `pci_acpi_scan_root`; dock predicate `is_dock_device`.
- Dependencies/integration: sits above `acpi_bus.h` concepts and below subsystem drivers that bind power buttons, thermal zones, PCI roots, ECs, and docks.
- Risks/study notes: many identifiers are Linux-fabricated, not firmware-provided; several entry points are conditionally stubbed, so callers must tolerate `NULL`/`0` behavior when `CONFIG_PCI` or `CONFIG_ACPI_DOCK` is off.
