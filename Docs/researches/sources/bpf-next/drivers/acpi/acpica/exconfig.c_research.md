# Research: sources/bpf-next/drivers/acpi/acpica/exconfig.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exconfig.c`
- Purpose: executor support for dynamic namespace reconfiguration, mainly AML `Load`, `LoadTable`, and `Unload`.
- Important symbols: `acpi_ex_add_table()` creates a `ACPI_REFCLASS_TABLE` handle object carrying a table index; `acpi_ex_load_table_op()` finds a table by signature/OEM IDs, resolves optional root/parameter namespace paths, loads it, initializes new objects, and optionally stores parameter data; `acpi_ex_region_read()` reads a region bytewise through the region handler; `acpi_ex_load_op()` loads a table from a system-memory region or buffer by copying the table first; `acpi_ex_unload_table()` currently warns and returns `AE_NOT_IMPLEMENTED` semantics even though it still validates the handle and calls `acpi_tb_unload_table`.
- Dependencies: table manager (`acpi_tb_*`), namespace lookup/init, interpreter enter/exit around operations that must not hold interpreter lock, address-space dispatch for region-backed loads.
- Integration role: dynamic table ingestion path from AML into ACPICA’s table and namespace subsystems.
- Risks: loaded tables are always copied because backing memory/buffers may become unstable; `Unload` is explicitly unsupported for compatibility/host-support reasons; optional parameter-path store triggers unload cleanup on failure.
- Study notes: watch the interpreter lock transitions around table manager calls; this file is mostly about subsystem boundary management, not AML parsing.
