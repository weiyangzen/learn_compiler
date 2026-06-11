# Research: sources/bpf-next/drivers/acpi/acpica/exoparg1.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exoparg1.c`
- Purpose: executes AML opcodes with 0 or 1 input operand across several dispatcher entrypoints (`acpi_ex_opcode_0A_0T_1R`, `1A_0T_0R`, `1A_1T_1R`, `1A_0T_1R`), and writes results into `walk_state->result_obj` or target operands via `acpi_ex_store`.
- Important symbols/config: heavy opcode switch on `walk_state->opcode`; integer-width behavior depends on `ACPI_INTEGER_BIT_SIZE`, `acpi_gbl_integer_nybble_width`, `acpi_gbl_integer_byte_width`; `_OBSOLETE_CODE` gates old `Load` path.
- Dependencies/integration: sits in the AML executor layer and calls core helpers for object creation, conversion, storage, namespace resolution, field reads, mutex/event/system ops, and table load/unload (`acpi_ut_create_*`, `acpi_ex_store`, `acpi_ex_resolve_multiple`, `acpi_ex_get_object_reference`, `acpi_ds_get_*_arguments`, `acpi_ex_system_*`).
- Risks/study notes: this file is reference-count sensitive; `Store`, `RefOf`/`DerefOf`, `ConditionalRefOf`, and conversion ops deliberately reuse or detach operand references. `DerefOf` has many type-dependent paths (named nodes, locals/args, strings, index refs, field refs), so it is a common place for lifetime or operand-type regressions.
