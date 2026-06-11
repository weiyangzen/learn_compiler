# Research: sources/bpf-next/drivers/acpi/acpica/tbutils.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbutils.c`
Purpose: core table-manager utilities for FACS selection, DSDT corruption detection/copying, root-table parsing, and table reference counting. Key symbols: `acpi_tb_initialize_facs`, `acpi_tb_check_dsdt_header`, `acpi_tb_copy_dsdt`, `acpi_tb_parse_root_table`, `acpi_tb_get_root_table_entry`, `acpi_tb_get_table`, `acpi_tb_put_table`. Dependencies: OS memory map/unmap, checksum verification, standard-table installation, FADT parsing, root table globals and validation counts. Integration role: this file turns RSDP/RSDT/XSDT contents into installed descriptors and manages descriptor lifetime/validation references. Risks/study notes: 64-bit XSDT entries may be truncated on 32-bit builds with warning; `validation_count` saturates at `ACPI_MAX_TABLE_VALIDATIONS`; `acpi_tb_copy_dsdt` intentionally changes table origin/ownership to protect against BIOS mutation.
