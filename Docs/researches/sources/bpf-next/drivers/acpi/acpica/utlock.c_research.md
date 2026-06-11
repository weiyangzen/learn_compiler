# Research: sources/bpf-next/drivers/acpi/acpica/utlock.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utlock.c`
Purpose: minimal reader/writer lock abstraction on top of OS mutexes. Key symbols: `acpi_ut_create_rw_lock`, `acpi_ut_delete_rw_lock`, `acpi_ut_acquire_read_lock`, `acpi_ut_release_read_lock`, `acpi_ut_acquire_write_lock`, `acpi_ut_release_write_lock`. Dependencies: OS mutex APIs and `struct acpi_rw_lock`. Integration role: synchronization primitive for ACPICA internal data that benefits from many-reader/single-writer semantics without a host-provided RW lock. Risks/study notes: implementation is reader-preference and can theoretically starve writers; correctness depends on `num_readers` changes being serialized by `reader_mutex`.
