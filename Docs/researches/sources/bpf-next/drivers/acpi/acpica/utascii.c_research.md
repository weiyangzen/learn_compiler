# Research: sources/bpf-next/drivers/acpi/acpica/utascii.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utascii.c`
Purpose: validate ACPI namesegs and repair printable ASCII output. Key symbols: `acpi_ut_valid_nameseg`, `acpi_ut_valid_name_char`, `acpi_ut_check_and_repair_ascii`. Dependencies: only common macros and C classification helpers. Integration role: low-level signature/name validation used by table lookup and namespace/debug formatting. Risks/study notes: name validation permits `'!'` only in position 3 for `ASF!`; repair function stops at NUL and replaces non-printables with space, not `?`.
