# Research: sources/bpf-next/drivers/acpi/acpica/dsopcode.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dsopcode.c`
- Purpose: dispatcher runtime support for evaluating operands of region, table-region, data-object, bank-field, and buffer-field declarations and finalizing the resulting objects.
- Important symbols: `acpi_ds_initialize_region`, `acpi_ds_eval_buffer_field_operands`, `acpi_ds_eval_region_operands`, `acpi_ds_eval_table_region_operands`, `acpi_ds_eval_data_object_operands`, `acpi_ds_eval_bank_field_operands`; internal helper `acpi_ds_init_buffer_field` does the field bit math.
- Dependencies/integration: uses operand creation/resolution, namespace-attached objects, address-range bookkeeping, table lookup APIs, and field/object prep helpers. This is the execution-side complement to the creation logic in `dsfield.c`/`dsobject.c`.
- Risks/study notes: `CreateField` length-zero is rejected, and all create-field variants enforce target-buffer bounds; zero-length opregions only warn; buffer-field lifetime management manually adjusts the host buffer reference count to match the field object, which is an important ownership detail to verify when tracing leaks or premature frees.
