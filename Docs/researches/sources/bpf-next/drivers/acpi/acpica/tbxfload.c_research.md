# Research: sources/bpf-next/drivers/acpi/acpica/tbxfload.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbxfload.c`
Purpose: public/external table load and unload flow, plus namespace loading from installed AML-bearing tables. Key symbols: exported `acpi_load_tables`, `acpi_install_table`, `acpi_install_physical_table`, `acpi_load_table`, `acpi_unload_parent_table`, `acpi_unload_table`, and internal `acpi_tb_load_namespace`. Dependencies: region-handler setup, namespace loader/initializer, table install-and-load helpers, table mutex, root node/global DSDT state. Integration role: transitions from “tables discovered/installed” to “AML namespace active,” and supports host-directed dynamic SSDT/OEMx load/unload. Risks/study notes: DSDT is mandatory and unload-protected; SSDT/PSDT/OSDT failures are accumulated without aborting the full load; copying DSDT locally changes later corruption-detection behavior and ownership.
