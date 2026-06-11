# Research: sources/bpf-next/arch/x86/kernel/acpi/boot.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/boot.c`
- Purpose: x86 ACPI boot glue for early table discovery, MADT/FADT/HPET parsing, interrupt model selection, CPU/IOAPIC enumeration, and ACPI-driven hotplug helpers.
- Important symbols/config: global policy flags like `acpi_disabled`, `acpi_noirq`, `acpi_pci_disabled`, `acpi_lapic`, `acpi_ioapic`, `acpi_irq_model`; boot params via `early_param("acpi", ...)`, `early_param("pci", ...)`, `early_param("acpi_sci", ...)`; DMI quirk tables `acpi_dmi_table` and `_late`.
- Dependencies: ACPI core table walkers (`acpi_table_parse*`), x86 APIC/IOAPIC topology code (`topology_register_apic`, `mp_register_ioapic`, `mp_map_gsi_to_irq`), DMI, HPET, PCI ACPI init, Xen/hypervisor detection, e820 reservation.
- Integration role: this is the handoff layer between firmware ACPI tables and x86 runtime topology/IRQ setup; it also exposes exported helpers used elsewhere (`acpi_register_gsi`, `acpi_gsi_to_irq`, `acpi_map_cpu`, `acpi_register_ioapic`, `acpi_get_cpu_uid`).
- Risks: heavy dependence on firmware correctness and ordering; many mutable globals influence later subsystems; IRQ override handling is full of compatibility quirks; IOAPIC registration and hotplug rely on lock discipline around `acpi_ioapic_lock`.
- Study notes: follow the init flow `acpi_boot_table_init()` -> `early_acpi_boot_init()` -> `acpi_boot_init()`; MADT parsing is split into early LAPIC-address setup and later full LAPIC/IOAPIC enumeration; SCI setup and ISA-to-GSI overrides are key to understanding ACPI interrupt routing.
