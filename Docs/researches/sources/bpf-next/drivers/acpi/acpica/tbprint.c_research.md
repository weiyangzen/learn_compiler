# Research: sources/bpf-next/drivers/acpi/acpica/tbprint.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbprint.c`
Purpose: sanitize and print ACPI table headers for diagnostics. Key symbols: `acpi_tb_fix_string`, `acpi_tb_cleanup_table_header`, `acpi_tb_print_table_header`; special formatting exists for FACS, RSDP, and CDAT, with a GCC diagnostic suppression around possible overread warnings. Dependencies: ACPI signature helpers, global `acpi_gbl_CDAT`, standard logging macros. Integration role: shared observability layer for table discovery/install/check paths. Risks/study notes: string cleanup is defensive against firmware garbage; the CDAT path explicitly bypasses common-header assumptions.
