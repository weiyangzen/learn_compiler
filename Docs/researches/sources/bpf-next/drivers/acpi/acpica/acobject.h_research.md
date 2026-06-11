# Research: sources/bpf-next/drivers/acpi/acpica/acobject.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acobject.h`
- Purpose: definition of `union acpi_operand_object`, ACPICA’s central runtime object representation.
- Important symbols/config: common header layout `ACPI_OBJECT_COMMON_HEADER`; concrete object structs for integers, strings, buffers, packages, methods, mutexes, regions, devices, processors, thermal zones, fields, handlers, references, extra/data/cache objects; descriptor-type enum and `union acpi_descriptor`.
- Dependencies: namespace nodes, handler callback types, thread state, internal method typedef, region/GPE-related types.
- Integration role: all AML runtime values and many internal handlers are carried through this union; it is the interpreter’s core data model.
- Risks: explicit packing/alignment choices are critical; common-field placement must match namespace-node expectations; reference counting and flag bits drive lifetime and state validity across many code paths.
- Study notes: understand the common header, then the major families: simple data, executable objects, notification-capable objects, field objects, handlers, references, and extra metadata.
