# Research: sources/bpf-next/drivers/acpi/acpica/exstoren.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exstoren.c`
- Purpose: resolves source objects for store operations and performs object-to-object stores with optional implicit conversion.
- Important symbols/config: `acpi_ex_resolve_object` constrains source types based on target type and skips extra validation for `CopyObject`; `acpi_ex_store_object_to_object` either copies directly or converts source to the destination type first.
- Dependencies/integration: used by `exstore.c` for named-node stores and relies on `acpi_ex_resolve_to_value`, `acpi_ex_convert_to_target_type`, `acpi_ex_store_string_to_string`, `acpi_ex_store_buffer_to_buffer`.
- Risks/study notes: `source_desc` local is not refreshed after `acpi_ex_resolve_to_value`, so the later type check still consults the pre-resolution pointer; that is worth double-checking as a possible correctness hazard. Package stores replace the destination object rather than mutating in place.
