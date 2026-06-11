# Research: sources/bpf-next/include/acpi/acexcep.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acexcep.h`
- Purpose: defines the `acpi_status` error/control namespace, classification macros, and optionally the string tables used by `acpi_format_exception`.
- Important symbols: class tags `AE_CODE_*`, constructors `EXCEP_ENV/PGM/TBL/AML/CTL`, predicate macros like `ACPI_AML_EXCEPTION(status)`, success helpers `ACPI_SUCCESS/FAILURE`, and the full status catalog from `AE_ERROR` through AML/control-flow statuses such as `AE_AML_BAD_OPCODE` and `AE_CTRL_RETURN_VALUE`.
- Dependencies/integration: depends on `acpi_status` type from ACPICA core types; when `ACPI_DEFINE_EXCEPTION_TABLE` is set, this header emits the static exception-name arrays directly, so it is both API and data-definition header.
- Risks/study notes: control statuses share the same type as errors, so callers must distinguish real failures from interpreter control flow; the exception tables are conditionally compiled and struct layout changes when `ACPI_HELP_APP` / `ACPI_ASL_COMPILER` are enabled.
