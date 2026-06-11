# Research: sources/bpf-next/drivers/acpi/acpica/dsmthdat.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dsmthdat.c`
- Purpose: storage model for control-method locals and arguments, including pseudo-namespace nodes, initialization, get/set/delete helpers, and `Store()` semantics for args/locals.
- Important symbols: `acpi_ds_method_data_init`, `acpi_ds_method_data_delete_all`, `acpi_ds_method_data_init_args`, `acpi_ds_method_data_get_node`, `acpi_ds_method_data_get_value`, `acpi_ds_store_object_to_local`; internal helpers manage reference counts and slot deletion.
- Dependencies/integration: used by operand resolution and method execution; pseudo-nodes with `ANOBJ_METHOD_ARG`/`ANOBJ_METHOD_LOCAL` let `RefOf`/`DeRefOf` treat locals and args like namespace objects.
- Risks/study notes: uninitialized args/locals raise AML errors unless interpreter slack is enabled, in which case zero-integer objects are synthesized; storing into an arg that contains a `RefOf` reference performs indirect store to the target node, a key ACPICA semantic edge case.
