# Research: sources/bpf-next/drivers/acpi/acpica/acstruct.h

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acstruct.h`
- Purpose: defines key ACPICA internal runtime structs for parser/interpreter execution, especially method walking and object evaluation state.
- Important symbols: `struct acpi_walk_state` is the main execution context, holding parser state, operand/result stacks, locals/args, current AML position, callbacks, and method metadata. Other notable structs are `acpi_init_walk_info`, `acpi_evaluate_info`, `acpi_device_walk_info`, and `union acpi_aml_operands`.
- Integration role: this is glue between parser, namespace, interpreter, and debugger. For example, `acpi_evaluate_info` carries node resolution, predefined-name metadata, return-object tracking, and flags such as `ACPI_IGNORE_RETURN_VALUE`.
- Dependencies: references many ACPICA core types (`acpi_namespace_node`, `acpi_parse_state`, `acpi_operand_object`, `acpi_generic_state`, `acpi_thread_state`, predefined info tables).
- Risks/study notes: `acpi_walk_state` is pointer-heavy and lifetime-sensitive; many fields are reused across parse/load/execute phases. Understanding which fields are valid only during method execution versus table load is important before changing traversal or debugger code.
