# Research: sources/bpf-next/drivers/acpi/acpica/exoparg6.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exoparg6.c`
- Purpose: executes 6-argument AML opcodes, specifically `Match` and `LoadTable`.
- Important symbols/config: static helper `acpi_ex_do_match` implements `MTR/MEQ/MLE/MLT/MGE/MGT` semantics by inverting operand order when calling generic logical helpers so implicit conversion still follows the match object’s type.
- Dependencies/integration: `AML_MATCH_OP` walks package elements and relies on `acpi_ex_do_logical_op`; `AML_LOAD_TABLE_OP` delegates to `acpi_ex_load_table_op`.
- Risks/study notes: `Match` treats `NULL` package elements as non-matching and returns `ACPI_UINT64_MAX` when no match is found, which is easy to mishandle if a caller expects a separate status. The package start index is range-checked before iteration.
