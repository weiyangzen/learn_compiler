# Research: sources/bpf-next/drivers/acpi/acpica/rsinfo.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsinfo.c`
Purpose: central registry of resource conversion dispatch tables and descriptor size metadata.

Important symbols/configuration:
- `acpi_gbl_set_resource_dispatch`, `acpi_gbl_get_resource_dispatch`: top-level AML<->resource conversion dispatch.
- `acpi_gbl_convert_resource_serial_bus_dispatch`: subtype dispatch for serial-bus resources.
- Debug-only dispatch: `acpi_gbl_dump_resource_dispatch`, `acpi_gbl_dump_serial_bus_dispatch`.
- Size tables: `acpi_gbl_aml_resource_sizes`, `acpi_gbl_resource_struct_sizes`, `acpi_gbl_aml_resource_serial_bus_sizes`, `acpi_gbl_resource_struct_serial_bus_sizes`.

Dependencies:
- Depends on conversion arrays defined across `rsaddr.c`, `rsio.c`, `rsirq.c`, `rsmemory.c`, `rsserial.c`.
- Consumed by `rslist.c`, `rscalc.c`, and debug code.

Integration role:
- Single place that binds resource type IDs and AML descriptor names to concrete converter tables and nominal sizes.

Risks:
- Every new resource type must be added consistently to multiple arrays; omission creates mismatched conversion, sizing, or debug coverage.
- `NULL` entries are intentional for reserved or subtype-dispatched types; callers must special-case them correctly.

Study notes:
- The file documents ACPICA’s indexing model: internal arrays are keyed by `acpi_resource_type`, AML descriptor arrays by small/large descriptor encoding.
- Serial bus is the main exception to direct dispatch and goes through a subtype table.
