# Research: sources/bpf-next/drivers/acpi/acpica/utalloc.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utalloc.c`
Purpose: local allocation support, cache creation/deletion, and `struct acpi_buffer` validation/initialization. Key symbols: optional default `acpi_os_allocate_zeroed`, `acpi_ut_create_caches`, `acpi_ut_delete_caches`, `acpi_ut_validate_buffer`, `acpi_ut_initialize_buffer`. Dependencies: OS cache APIs, many global cache handles, optional compiler/debug allocation tracking. Integration role: shared memory-management substrate for ACPICA object/state/parser caches and public buffer-return conventions. Risks/study notes: `ACPI_ALLOCATE_BUFFER` intentionally bypasses internal tracking via direct `acpi_os_allocate`; `acpi_ut_initialize_buffer` overwrites `buffer->length` with required size even on overflow return, which callers must understand.
