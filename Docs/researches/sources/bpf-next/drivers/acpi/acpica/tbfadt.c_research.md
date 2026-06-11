# Research: sources/bpf-next/drivers/acpi/acpica/tbfadt.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbfadt.c`
Purpose: normalize the firmware-provided FADT into ACPICA’s internal `struct acpi_table_fadt`, then derive DSDT/FACS table installs and PM register GAS definitions. Key symbols: `fadt_info_table` drives 32-bit/64-bit field conversion/validation, `fadt_pm_info_table` splits PM1 event blocks into status/enable GASes, `acpi_tb_parse_fadt`, `acpi_tb_create_local_fadt`, `acpi_tb_convert_fadt`, `acpi_tb_setup_fadt_registers`, `acpi_tb_select_address`, `acpi_tb_init_generic_address`. Dependencies: global table list/indexes, `acpi_tb_get_table`/`put_table`, checksum verification, standard table installation, many `acpi_gbl_*` policy flags (`use32_bit_fadt_addresses`, `use_default_register_widths`, reduced hardware). Integration role: this is the bridge from raw firmware FADT variants to the rest of ACPICA, which thereafter uses only normalized X/GAS fields and derived globals. Risks/study notes: many BIOS-tolerance paths silently warn-and-continue; `bit_width` truncates at 255 bits, GPEs are special-cased; reduced-hardware mode exits early; required vs optional register validation is table-driven and worth tracing when debugging sleep/event issues.
