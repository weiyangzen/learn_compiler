# Research: sources/bpf-next/drivers/acpi/acpica/dsinit.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dsinit.c`
- Purpose: post-table-load namespace walk that initializes objects owned by a table, primarily operation regions and control methods, while collecting summary counts.
- Important symbols: `acpi_ds_init_one_object` and `acpi_ds_initialize_objects`; counts include objects, devices, regions, methods, serialized methods, and auto-converted methods.
- Dependencies/integration: filters by table `owner_id`, calls `acpi_ds_initialize_region`, optionally `acpi_ds_auto_serialize_method`, and uses `acpi_ns_walk_namespace` without the usual reader lock as an intentional load-time choice.
- Risks/study notes: per-object failures are logged but do not abort the walk; method auto-serialization only applies to non-serialized methods and depends on global policy `acpi_gbl_auto_serialize_methods`; summary logging distinguishes DSDT from other AML tables.
