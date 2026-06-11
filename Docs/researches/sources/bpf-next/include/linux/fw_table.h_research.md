# Research: sources/bpf-next/include/linux/fw_table.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/fw_table.h`
Purpose: shared firmware-table parsing interface for ACPI and ACPI-like tables, including CDAT. Key symbols/configuration: `union fw_table_header`, `union acpi_subtable_headers`, `struct acpi_subtable_proc`, `acpi_parse_entries_array()`, `cdat_table_parse()`, and export macros that switch namespace depending on `CONFIG_ACPI`/`CONFIG_CXL_BUS`. Dependencies/integration: expects ACPI table struct definitions from elsewhere and supports non-ACPI CXL consumers. Risks/study notes: this is a narrow parsing contract; the export macro logic is the main integration nuance.
