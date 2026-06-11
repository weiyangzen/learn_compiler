# Research: sources/bpf-next/drivers/acpi/pci_root.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pci_root.c`
Purpose: ACPI PCI root bridge driver. It discovers root bridges, negotiates `_OSC`, scans root buses, manages hotplug/root resources, and exposes helpers for ACPI↔PCI mapping.

Important symbols/configuration:
- Scan handler `pci_root_handler` matches `PNP0A03`; bridge type is refined later by HID (`PNP0A08` PCIe, `ACPI0016` CXL).
- `_OSC` support/control bit tables plus decode helpers provide logging and negotiation state.
- `struct acpi_pci_root` state is filled in `acpi_pci_root_add()` and used by `pci_acpi_scan_root()` / `acpi_pci_root_create()`.

Dependencies/integration:
- Consumes `_SEG`, `_CRS`, `_BBN`, `_OSC`, and `_CBA`.
- Integrates with DMAR (`dmar_device_add/remove`), PCI core (`pci_create_root_bus`, scans, resource assignment), ACPI IOAPIC hotplug, and ACPI PM notifiers.
- Exports `acpi_is_root_bridge()`, `acpi_pci_find_root()`, and `acpi_get_pci_dev()`.

Risks:
- Missing bus range in `_CRS` falls back to guessed `[BBN-0xFF]` or `[0-0xFF]`, which may mis-size ECAM interpretation.
- Apple path bypasses `_OSC` entirely and assumes OS control.
- `_OSC` failure forces `no_aspm`; firmware/platform feature ownership mismatches can change runtime PCIe behavior substantially.
- Resource validation may merge or discard overlapping windows to fit Linux resource tree semantics, diverging from raw ACPI `_CRS`.

Study notes:
- `acpi_pci_root_create()` is the generic resource-to-host-bridge constructor reused beyond x86.
- Host bridge native feature flags are derived directly from granted `_OSC` bits.
- The code distinguishes boot-time enumeration from hot-add paths for resource survey and IOAPIC handling.
