# Research: sources/bpf-next/drivers/xen/acpi.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/acpi.c`
- Purpose: Xen-specific ACPI glue for sleep-state notification and PCI GSI lookup/export.
- Important symbols/config: `xen_acpi_notify_hypervisor_state()`, wrappers for normal/extended sleep, `xen_acpi_get_gsi_info()`, callback registration via `xen_acpi_register_get_gsi_func()`, and `xen_acpi_get_gsi_from_sbdf()`.
- Dependencies/integration: uses Xen platform hypercalls plus Linux ACPI PCI IRQ lookup/link allocation APIs; exports helper symbols for other Xen code.
- Risks: sleep control values are truncated to 8 or 16 bits depending on mode, with WARN and failure on overflow; GSI lookup uses ACPI-private structures inferred from `acpi_pci_irq_lookup()`.
- Study notes: this file is a bridge layer, not a full driver; its exported helpers are meant for other Xen/Dom0 PCI plumbing.
