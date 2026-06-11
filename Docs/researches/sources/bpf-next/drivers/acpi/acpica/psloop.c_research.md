# Research: sources/bpf-next/drivers/acpi/acpica/psloop.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psloop.c`
- Purpose: main iterative AML parse loop. Builds parse trees, descends into complex arguments, invokes dispatcher callbacks, and contains parser-level recovery logic.
- Important symbols: `acpi_ps_get_arguments()` and `acpi_ps_parse_loop()`. Special opcode handling exists for deferred bodies (`Method`, `Buffer`, `Package`, `VariablePackage`, `Region`, `While`).
- Dependencies/integration: depends on parser helpers from `psargs`, object creation/completion from `psobject/psparse`, dispatcher callbacks, and control-state helpers such as `acpi_ds_get_predicate_value()`. It is the main engine used by `acpi_ps_parse_aml()`.
- Risks: multiple recovery branches intentionally skip malformed scopes/packages and continue, especially for module-level parsing; this improves robustness but can hide partial parse loss. Deferred parsing of buffers/packages/method bodies changes what the parse tree contains in early passes.
- Study notes: the loop is explicitly non-recursive and scope-stack driven. It distinguishes “simple argument already decoded” from “complex argument requires pushing parser scope”.
