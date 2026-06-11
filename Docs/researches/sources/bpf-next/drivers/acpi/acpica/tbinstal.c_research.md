# Research: sources/bpf-next/drivers/acpi/acpica/tbinstal.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbinstal.c`
Purpose: verify, override, install, and uninstall table descriptors in the global root table list. Key symbols: `acpi_tb_install_standard_table`, `acpi_tb_install_table_with_override`, `acpi_tb_override_table`, `acpi_tb_uninstall_table`. Dependencies: temp-table acquisition/verification helpers, OS override callbacks (`acpi_os_table_override`, `acpi_os_physical_table_override`), table event notification, integer-width setup for DSDT. Integration role: main ingestion path for boot-time root-table entries and dynamic table loads, including override policy and duplicate/reload handling. Risks/study notes: SSDT installation can be globally disabled; `AE_CTRL_TERMINATE` is treated as a reload/unload special case; uninstall only frees internally virtual tables, so origin flags matter for ownership and leak avoidance.
