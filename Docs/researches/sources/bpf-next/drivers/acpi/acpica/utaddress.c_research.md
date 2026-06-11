# Research: sources/bpf-next/drivers/acpi/acpica/utaddress.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utaddress.c`
Purpose: maintain global lists of OpRegion address ranges for conflict detection in system memory and I/O spaces. Key symbols: `acpi_ut_add_address_range`, `acpi_ut_remove_address_range`, `acpi_ut_check_address_range`, `acpi_ut_delete_address_lists`. Dependencies: `acpi_gbl_address_range_list`, namespace node naming/path helpers, allocation/free and warning macros. Integration role: runtime safety/diagnostic support for overlapping Operation Regions. Risks/study notes: only `SystemMemory` and `SystemIO` are tracked; overlap detection is inclusive-endpoint based (`end = start + length - 1`), so zero-length callers would be problematic if ever passed in.
