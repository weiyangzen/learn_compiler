# Research: sources/bpf-next/drivers/acpi/acpica/tbfind.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbfind.c`
Purpose: locate an installed ACPI table in `acpi_gbl_root_table_list` by signature/OEM ID/OEM table ID. Key symbol: `acpi_tb_find_table`; it validates the nameseg, bounds OEM strings, normalizes a temporary header, acquires `ACPI_MTX_TABLES`, lazily validates/maps candidate tables, and returns the matching index. Dependencies: `acpi_ut_valid_nameseg`, root table list globals, `acpi_tb_validate_table`, table mutex helpers. Integration role: lookup utility for table consumers that need stable indices rather than direct physical scanning. Risks/study notes: matching permits empty OEM strings as wildcards; physical tables may be mapped on demand during search; failure paths unlock via shared exit label, so lock discipline is central.
