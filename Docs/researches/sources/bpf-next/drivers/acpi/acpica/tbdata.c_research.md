# Research: sources/bpf-next/drivers/acpi/acpica/tbdata.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbdata.c`
Purpose: table-manager support for acquiring, validating, deduplicating, loading, unloading, and tracking ACPI tables in the global root table list.

Important symbols/configuration:
- Acquire/release lifecycle: `acpi_tb_init_table_descriptor`, `acpi_tb_acquire_table`, `acpi_tb_release_table`, `acpi_tb_acquire_temp_table`, `acpi_tb_release_temp_table`, `acpi_tb_validate_table`, `acpi_tb_invalidate_table`, `acpi_tb_validate_temp_table`.
- Verification/dedup: `acpi_tb_compare_tables`, `acpi_tb_check_duplication`, `acpi_tb_verify_temp_table`.
- Root-list management: `acpi_tb_resize_root_table_list`, `acpi_tb_get_next_table_descriptor`, `acpi_tb_terminate`.
- Namespace ownership/load state: `acpi_tb_delete_namespace_by_owner`, `acpi_tb_allocate_owner_id`, `acpi_tb_release_owner_id`, `acpi_tb_get_owner_id`, `acpi_tb_is_table_loaded`, `acpi_tb_set_table_loaded_flag`, `acpi_tb_load_table`, `acpi_tb_install_and_load_table`, `acpi_tb_unload_table`, `acpi_tb_notify_table`.

Dependencies:
- Uses global root table list state, OS memory map/unmap hooks, checksum validation, namespace loader/deleter, event/GPE updates, and ACPICA mutex/RW-lock services.

Integration role:
- Not part of the resource-conversion pipeline; this is adjacent ACPICA infrastructure for table lifecycle management, but it shares the same repository subset and public export surface.

Risks:
- Duplication checking compares full table contents and preserves unloaded duplicates in the root list; that trades simplicity for unbounded list growth.
- Temporary table validation behavior changes when `acpi_gbl_enable_table_validation` is disabled, using header-only mapping as a workaround.
- Several paths rely on correct table-origin flags to decide whether memory is mapped/unmapped or directly referenced.

Study notes:
- Table descriptors separate physical address/origin from mapped pointer state; validation transitions a descriptor into a usable state.
- Load/unload logic is tightly coordinated with namespace ownership IDs and table event notifications.
