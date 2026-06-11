# Research: sources/bpf-next/drivers/acpi/acpica/utdecode.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utdecode.c`
Purpose: decode ACPICA enums/IDs into printable names and expose namespace-type property tables. Key symbols: `acpi_gbl_ns_properties`, `acpi_ut_get_region_name`, `acpi_ut_get_event_name`, `acpi_ut_get_type_name`, `acpi_ut_get_object_type_name`, `acpi_ut_get_node_name`, `acpi_ut_get_descriptor_name`, `acpi_ut_get_reference_name`, `acpi_ut_get_mutex_name`, optional notify/ARGP decoders, `acpi_ut_valid_object_type`. Dependencies: namespace globals/root node, descriptor macros, AML parser constants. Integration role: debug/reporting metadata layer used throughout errors, tracing, and diagnostics. Risks/study notes: several tables must stay index-aligned with enum definitions; `acpi_ut_get_node_name` repairs names in place before returning them, so it is not purely read-only.
