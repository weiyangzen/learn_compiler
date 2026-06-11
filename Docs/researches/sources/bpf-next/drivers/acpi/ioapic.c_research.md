# Research: sources/bpf-next/drivers/acpi/ioapic.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/ioapic.c`
- Purpose: hotplug-oriented ACPI IOAPIC/IOxAPIC manager for I/O interrupt controllers discovered after boot.
- Important symbols/config: `struct acpi_pci_ioapic`; namespace walker `handle_ioapic_add`; exported `acpi_ioapic_add`, `pci_ioapic_remove`, `acpi_ioapic_remove`.
- Dependencies: ACPI namespace walking, `_GSB`, `_CRS`, optional PCI backing device acquisition, global IOMEM resource insertion, low-level ACPI IOAPIC register/unregister helpers.
- Integration role: when new ACPI roots appear, this code discovers interrupt controllers, reserves MMIO/PCI resources, and registers GSIs with the kernel interrupt infrastructure.
- Risks: hotplug only; boot IOAPICs are assumed already handled elsewhere. Resource sourcing is complex because it prefers PCI BAR0 over `_CRS`, and failure cleanup has several branches. Namespace/device duplication is tracked manually in `ioapic_list`.
- Study notes: `acpi_is_ioapic()` requires `_GSB` plus HID `ACPI0009` or `ACPI000A`; that is the key admission filter.
