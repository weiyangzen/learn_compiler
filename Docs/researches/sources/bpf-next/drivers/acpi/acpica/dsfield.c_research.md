# Research: sources/bpf-next/drivers/acpi/acpica/dsfield.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dsfield.c`
- Purpose: dispatcher support for creating buffer fields, operation-region fields, bank fields, and index fields, including namespace entry creation and field-list parsing.
- Important symbols: `acpi_ds_create_buffer_field`, `acpi_ds_get_field_names`, `acpi_ds_create_field`, `acpi_ds_init_field_objects`, `acpi_ds_create_bank_field`, `acpi_ds_create_index_field`; `ACPI_ASL_COMPILER` adds `acpi_ds_create_external_region`.
- Dependencies/integration: mixes namespace lookups, parse-op traversal, `acpi_create_field_info`, deferred AML storage in secondary objects, and `acpi_ex_prep_field_value` to finish field-object construction.
- Risks/study notes: field bit-position overflow is explicitly checked; `Connection()` handling switches between inline resource buffers and named templates; bank-field creation overloads `info.data_register_node` to stash the parent parse op, which is documented as a workaround/hack.
