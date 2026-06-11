# Research: sources/bpf-next/drivers/acpi/glue.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/glue.c`
- Purpose: generic ACPI-to-physical-device binding layer. It links Linux `struct device` instances to ACPI companions and maintains sysfs linkage.
- Important symbols/config: bus-type registry (`register_acpi_bus_type`, `unregister_acpi_bus_type`), child lookup helpers (`acpi_find_child_device`, `acpi_find_child_by_adr`), bind/unbind helpers (`acpi_bind_one`, `acpi_unbind_one`), notification entrypoints (`acpi_device_notify`, `acpi_device_notify_remove`).
- Dependencies: ACPI scan/device objects, sysfs links, PCI ACPI setup/cleanup, platform MSI domain configuration, custom `acpi_bus_type` match/find/setup callbacks.
- Integration role: central glue used when real kernel devices appear so they can inherit ACPI firmware context, wakeup metadata, handler `bind/unbind` hooks, and cross-links (`physical_node*`, `firmware_node`).
- Risks: ambiguous `_ADR` matching is heuristic-scored because firmware can be inconsistent. Binding takes references on both device and ACPI node; misuse of bind/unbind order leaks refs or stale sysfs links.
- Study notes: the duplicate-_ADR logic in `find_child_checks()` is important; it encodes Linux’s best-effort resolution of broken firmware namespace layouts.
