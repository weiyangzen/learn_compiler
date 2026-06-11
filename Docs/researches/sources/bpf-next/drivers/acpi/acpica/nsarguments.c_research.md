# Research: sources/bpf-next/drivers/acpi/acpica/nsarguments.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsarguments.c`
- Purpose: validates method/object argument counts and argument types, especially for predefined ACPI names.
- Important symbols: `acpi_ns_check_argument_types`, `acpi_ns_check_acpi_compliance`, `acpi_ns_check_argument_count`.
- Dependencies: predefined metadata in `acpredef.h`, node method metadata, warning macros, `ANOBJ_EVALUATED` suppression flag.
- Integration role: front-end validation layer invoked before method/object evaluation in `nseval.c`.
- Risks: repeated warnings are suppressed by marking nodes evaluated, which also suppresses later diagnostics; non-predefined names only get count checks, not type checks.
- Study notes: predefined checks compare caller-supplied args against ACPI spec, while non-predefined checks compare against AML-declared param count; non-method objects with args only generate informational diagnostics.
