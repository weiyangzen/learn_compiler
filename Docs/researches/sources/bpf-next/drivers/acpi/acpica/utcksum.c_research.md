# Research: sources/bpf-next/drivers/acpi/acpica/utcksum.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utcksum.c`
Purpose: checksum generation and verification for ACPI tables, mainly application/disassembler-oriented build paths. Key symbols: `acpi_ut_verify_checksum`, `acpi_ut_verify_cdat_checksum`, `acpi_ut_generate_checksum`, `acpi_ut_checksum`. Dependencies: ACPI signatures, checksum-abort compile option, global `acpi_gbl_CDAT`. Integration role: common integrity checks for table ingestion/printing/utilities. Risks/study notes: `acpi_ut_verify_checksum` ignores the caller’s `length` and re-reads `table->length`; FACS and S3PT are exempt; CDAT verification writes back `cdat_table->checksum = checksum`, which is an observable mutation.
