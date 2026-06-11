# Research: sources/bpf-next/drivers/acpi/acpica/nsxfobj.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsxfobj.c`
- Purpose: simple public object-handle queries: get object type, parent, and next child/peer of a given type.
- Important symbols: `acpi_get_type()`, `acpi_get_parent()`, `acpi_get_next_object()`.
- Dependencies/integration: all APIs validate handles via `acpi_ns_validate_handle()`, hold `ACPI_MTX_NAMESPACE`, and delegate iteration to `acpi_ns_get_next_node_typed()`.
- Risks: root-handle behavior is special-cased (`ACPI_TYPE_ANY` for type, `AE_NULL_ENTRY` for parent). `acpi_get_next_object()` ignores `parent` whenever `child` is non-null, so callers must track iteration state correctly.
- Study notes: this is a thin public wrapper layer over internal namespace primitives, with little policy beyond validation and locking.
