# Research: sources/bpf-next/drivers/acpi/acpica/utmutex.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utmutex.c`
Purpose: creates, destroys, acquires, and releases ACPICA’s internal global mutexes/locks.

Important symbols/configuration: initialization/teardown via `acpi_ut_mutex_initialize` and `acpi_ut_mutex_terminate`; per-mutex lifecycle via static `acpi_ut_create_mutex` / `acpi_ut_delete_mutex`; runtime APIs `acpi_ut_acquire_mutex` and `acpi_ut_release_mutex`. `ACPI_MUTEX_DEBUG` enables ordering and re-acquire diagnostics.

Dependencies/integration: wraps OSL primitives like `acpi_os_create_mutex`, `acpi_os_acquire_mutex`, `acpi_os_create_lock`, `acpi_os_create_raw_lock`, and ACPICA globals such as `acpi_gbl_mutex_info`, `acpi_gbl_osi_mutex`, and `acpi_gbl_namespace_rw_lock`. These locks protect owner IDs, memory tracking, `_OSI` list updates, namespace access, and more.

Risks: initialization has several independent allocations but no rollback path on mid-sequence failure. Mutex ordering enforcement exists only under `ACPI_MUTEX_DEBUG`; production builds rely on callers obeying the ordering contract.

Study notes: internal mutex ownership tracking is explicit through `thread_id` and `use_count`, but release path only clears `thread_id` before OSL unlock and does not validate recursion beyond debug checks.
