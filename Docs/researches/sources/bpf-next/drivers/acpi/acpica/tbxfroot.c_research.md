# Research: sources/bpf-next/drivers/acpi/acpica/tbxfroot.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbxfroot.c`
Purpose: find and validate the RSDP in firmware memory. Key symbols: `acpi_tb_get_rsdp_length`, `acpi_tb_validate_rsdp`, exported `acpi_find_root_pointer`, `acpi_tb_scan_memory_for_rsdp`. Dependencies: fixed physical scan windows/constants, OS memory mapping, checksum helpers. Integration role: earliest firmware discovery entrypoint before root-table parsing. Risks/study notes: EBDA scanning is bounded to avoid crossing into VGA space; both standard and extended RSDP checksums are enforced for revision >= 2; this code is heavily platform/firmware-assumption dependent and useful when diagnosing boot discovery failures.
