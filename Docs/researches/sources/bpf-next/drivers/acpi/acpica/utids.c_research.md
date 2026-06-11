# Research: sources/bpf-next/drivers/acpi/acpica/utids.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utids.c`
Purpose: execute standard device-identification methods and normalize results into returned ID structures. Key symbols: `acpi_ut_execute_HID`, `acpi_ut_execute_UID`, `acpi_ut_execute_CID`, `acpi_ut_execute_CLS`. Dependencies: `acpi_ut_evaluate_object`, ID/string conversion helpers (`acpi_ex_eisa_id_to_string`, `acpi_ex_integer_to_string`, `acpi_ex_pci_cls_to_string`), ACPI PNP ID structs, object reference release. Integration role: typed wrappers over AML methods used by device enumeration and matching logic. Risks/study notes: `_CID` supports integer/string/package returns and validates each element type; all outputs are heap-allocated flattened structures, so ownership is with the caller.
