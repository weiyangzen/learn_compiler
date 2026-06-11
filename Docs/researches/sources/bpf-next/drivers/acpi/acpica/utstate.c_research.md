# Research: sources/bpf-next/drivers/acpi/acpica/utstate.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utstate.c`
Purpose: generic-state stack/object support for interpreter control flow, thread state, package walking, and reference-update bookkeeping.

Important symbols/configuration: stack ops `acpi_ut_push_generic_state` / `acpi_ut_pop_generic_state`; constructors `acpi_ut_create_generic_state`, `acpi_ut_create_thread_state`, `acpi_ut_create_update_state`, `acpi_ut_create_pkg_state`, `acpi_ut_create_control_state`; destructor `acpi_ut_delete_generic_state`.

Dependencies/integration: uses `acpi_gbl_state_cache` through `acpi_os_acquire_object` / `acpi_os_release_object`, sets descriptor subtypes like `ACPI_DESC_TYPE_STATE_THREAD`, and records current thread IDs via `acpi_os_get_thread_id`. Widely used by package walking and interpreter execution.

Risks: cache acquisition returns preallocated memory that is only partially initialized in each constructor, so correctness depends on all relevant per-flavor fields being overwritten before use. Zero thread ID is treated as invalid and coerced to `1`.

Study notes: this is a tagged-union allocator layer, not business logic by itself. Understanding `descriptor_type` values is key to following ACPICA state flows.
