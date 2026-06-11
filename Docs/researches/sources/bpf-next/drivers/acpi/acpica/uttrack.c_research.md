# Research: sources/bpf-next/drivers/acpi/acpica/uttrack.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/uttrack.c`
Purpose: debug-only allocation tracking, leak reporting, and tracked-memory wrappers for ACPICA.

Important symbols/configuration: compiled only with `ACPI_DBG_TRACK_ALLOCATIONS`; core APIs `acpi_ut_create_list`, `acpi_ut_allocate_and_track`, `acpi_ut_allocate_zeroed_and_track`, `acpi_ut_free_and_track`, `acpi_ut_dump_allocation_info`, `acpi_ut_dump_allocations`; internal list management via `acpi_ut_find_allocation`, `acpi_ut_track_allocation`, `acpi_ut_remove_allocation`.

Dependencies/integration: uses global memory-tracking structures like `acpi_gbl_global_list`, mutex `ACPI_MTX_MEMORY`, descriptor-name/type helpers, and `acpi_ut_safe_strncpy`. Tracks allocations in an address-ordered doubly linked list.

Risks: expensive linear tracking is debug-oriented and not intended for hot paths. `acpi_ut_remove_allocation` unlinks without first validating that the block is actually present in the list, so corruption/double-free diagnostics depend on earlier invariants and list integrity.

Study notes: freed user space is poisoned with `0xEA`, useful when reading follow-on dumps. Leak dump output distinguishes operand/parser/named descriptors when sizes match expected structs.
