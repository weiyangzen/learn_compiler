# Research: sources/bpf-next/drivers/acpi/acpica/exdump.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exdump.c`
- Purpose: heavy-duty interpreter/object debug dump support, enabled only under `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER`.
- Important symbols/configuration: large `acpi_exdump_info` tables describe how to print each operand-object flavor; `acpi_ex_dump_object()` is the generic table-driven dumper; `acpi_ex_dump_operand()`/`acpi_ex_dump_operands()` provide execution-time operand dumps; `acpi_ex_dump_namespace_node()` and `acpi_ex_dump_object_descriptor()` dump namespace nodes and attached objects; reference/package-specific helpers provide recursive detail.
- Dependencies: ACPICA debug macros, object layout knowledge (`ACPI_EXD_OFFSET`, `ACPI_EXD_NSOFFSET`), namespace pathname conversion.
- Integration role: internal introspection tool for developers debugging interpreter state and object graphs.
- Risks: table-driven dumping depends on object layout staying consistent; linked-list dumpers explicitly guard against circular lists; region dumping follows `common.next_object` to a secondary object and assumes its type is sane.
- Study notes: this file is effectively a reference for `union acpi_operand_object` structure fields visible to the executor.
