# Research: sources/bpf-next/drivers/acpi/acpica/aclocal.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/aclocal.h`
- Purpose: core internal ACPICA data-type definitions shared across subsystems.
- Important symbols/config: mutex/lock IDs, namespace node structure, table-list descriptors, predefined-name/package metadata, GPE/event structs, generic state union, parser structures (`acpi_parse_state`, `union acpi_parse_object`), debug/allocation structs, external/disassembler structs.
- Dependencies: foundational ACPICA scalar types/macros from earlier headers; many later headers only declare functions against these structs.
- Integration role: this is the main schema file for ACPICA internals; it defines the shapes of namespace, parser, event, and execution state.
- Risks: many structures are memory-layout sensitive; some fields exist only under feature macros, so ABI/layout differs by build; shared `descriptor_type` placement is a hard invariant across namespace/object/descriptor unions.
- Study notes: pay special attention to `struct acpi_namespace_node`, GPE structs, `union acpi_generic_state`, and `union acpi_parse_object`; most other headers are APIs over these types.
