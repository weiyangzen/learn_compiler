# Research: sources/bpf-next/drivers/acpi/acpica/utexcep.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utexcep.c`
Purpose: map `acpi_status` values to human-readable exception metadata. Key symbols: exported `acpi_format_exception` and `acpi_ut_validate_exception`, with exception tables enabled via `ACPI_DEFINE_EXCEPTION_TABLE`. Dependencies: global exception-name arrays segmented by status-code class. Integration role: shared status-text provider for virtually all ACPICA diagnostics. Risks/study notes: unknown codes trigger an internal `ACPI_ERROR` before returning `"UNKNOWN_STATUS_CODE"`; decoding relies on bitmask partitioning into environmental/programmer/table/AML/control classes.
