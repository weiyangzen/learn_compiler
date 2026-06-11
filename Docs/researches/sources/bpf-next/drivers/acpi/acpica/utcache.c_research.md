# Research: sources/bpf-next/drivers/acpi/acpica/utcache.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utcache.c`
Purpose: optional local object-cache implementation when `ACPI_USE_LOCAL_CACHE` is enabled. Key symbols: `acpi_os_create_cache`, `acpi_os_purge_cache`, `acpi_os_delete_cache`, `acpi_os_release_object`, `acpi_os_acquire_object`. Dependencies: `ACPI_MTX_CACHES`, descriptor pointer/type tagging macros, allocation helpers, optional allocation tracking. Integration role: performance layer beneath namespace/state/object allocations when the host does not supply a different cache model. Risks/study notes: cached objects are poisoned with `0xCA` and tagged `ACPI_DESC_TYPE_CACHED`; release frees immediately when depth is full; lock release before fresh allocation avoids deadlock with zeroed allocator paths.
