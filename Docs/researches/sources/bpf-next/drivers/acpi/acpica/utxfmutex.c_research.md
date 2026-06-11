# Research: sources/bpf-next/drivers/acpi/acpica/utxfmutex.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utxfmutex.c`
Purpose: external driver-facing access to AML mutex objects by handle/pathname.

Important symbols/configuration: static resolver `acpi_ut_get_mutex_object`; exported APIs `acpi_acquire_mutex` and `acpi_release_mutex`.

Dependencies/integration: uses namespace lookup via `acpi_get_handle`, node typing (`ACPI_TYPE_MUTEX`), attached-object retrieval via `acpi_ns_get_attached_object`, and then directly acquires/releases the underlying `mutex_obj->mutex.os_mutex`.

Risks: bypasses AML-level mutex semantics and interacts at the OSL mutex layer only; callers must understand this is for driver/AML coordination, not arbitrary interpreter state manipulation. Resolver accepts either `handle` or `pathname`, but not both null.

Study notes: failure modes cleanly distinguish bad path/type (`AE_TYPE`) from missing attached object (`AE_NULL_OBJECT`).
