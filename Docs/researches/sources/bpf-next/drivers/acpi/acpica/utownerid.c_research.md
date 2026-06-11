# Research: sources/bpf-next/drivers/acpi/acpica/utownerid.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utownerid.c`
Purpose: allocates and frees ACPICA owner IDs used to tag objects created by loaded tables or executing methods.

Important symbols/configuration: `acpi_ut_allocate_owner_id` and `acpi_ut_release_owner_id`. Allocation walks `acpi_gbl_owner_id_mask[]` using `acpi_gbl_last_owner_id_index` and `acpi_gbl_next_owner_id_offset` to spread reuse.

Dependencies/integration: guarded by `ACPI_MTX_CACHES` via `acpi_ut_acquire_mutex` / `acpi_ut_release_mutex`; uses macros like `ACPI_NUM_OWNERID_MASKS`, `ACPI_MUL_32`, `ACPI_DIV_32`, and `ACPI_MOD_32`. These IDs support cleanup of method/table-owned namespace/interpreter artifacts.

Risks: limit is effectively 4095 IDs, with the last bit permanently reserved to avoid overflow. Release clears caller storage before validation, so callers lose the original value even on invalid-release diagnostics.

Study notes: this is a compact bitmap allocator, not a refcounted handle table. Reuse discipline matters because exhaustion is treated as abnormal but possible under deep nesting or leaks.
