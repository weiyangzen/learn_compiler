# Research: sources/bpf-next/drivers/acpi/acpica/actables.h

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/actables.h`
- Purpose: public internal interface for ACPICA table discovery, validation, installation, loading, unloading, and owner-ID management.
- Important symbols: root-pointer helpers (`acpi_tb_get_rsdp_length`, `acpi_tb_validate_rsdp`, `acpi_tb_scan_memory_for_rsdp`), table lifecycle APIs (`acpi_tb_install_standard_table`, `acpi_tb_load_table`, `acpi_tb_unload_table`, `acpi_tb_delete_namespace_by_owner`), and FADT-specific hooks (`acpi_tb_parse_fadt`, `acpi_tb_create_local_fadt`).
- Integration role: this is the table manager boundary used by table parsing, namespace population, debugger table display, and override/install flows.
- Dependencies: requires core table structs like `acpi_table_desc`, `acpi_table_header`, `acpi_table_rsdp`, and namespace nodes.
- Risks/study notes: load-state and ownership bookkeeping are split across several helpers (`is_table_loaded`, owner ID allocation/release, invalidate/release). Changes here affect both physical/virtual origin handling and namespace lifetime.
