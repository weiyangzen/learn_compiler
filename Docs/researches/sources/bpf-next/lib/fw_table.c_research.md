# Research: sources/bpf-next/lib/fw_table.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/fw_table.c`
- Purpose: generic parser for ACPI and ACPI-like firmware tables with heterogeneous subtable header layouts.
- Important symbols: `enum acpi_subtable_type`, `struct acpi_subtable_entry`, helper accessors like `acpi_get_entry_type()` / `acpi_get_entry_length()`, the core walker `acpi_parse_entries_array()`, and wrapper `cdat_table_parse()`.
- Dependencies: ACPI type definitions from `<linux/acpi.h>`, firmware table abstractions from `<linux/fw_table.h>`, endian conversion for CDAT lengths, and handler descriptors `struct acpi_subtable_proc`.
- Integration role: centralizes “walk subtables and dispatch by type” logic so ACPI/CDAT clients only provide handlers and root-table offsets.
- Risks: parser correctness depends on caller-supplied `table_size` and handler-side validation; a zero `entry_len` is explicitly trapped to avoid infinite loops; diagnostics use `proc->id` in warnings/errors, which is only clearly correct for single-proc cases.
- Study notes: CDAT uses little-endian length fields and separate header structs, so the file abstracts both table-length and subtable-length extraction; `call_handler()` supports either a no-arg handler or a handler with caller `arg`.
