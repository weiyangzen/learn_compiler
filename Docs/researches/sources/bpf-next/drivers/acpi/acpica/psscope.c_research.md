# Research: sources/bpf-next/drivers/acpi/acpica/psscope.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psscope.c`
- Purpose: parser scope-stack management.
- Important symbols: `acpi_ps_get_parent_scope()`, `acpi_ps_has_completed_scope()`, `acpi_ps_init_scope()`, `acpi_ps_push_scope()`, `acpi_ps_pop_scope()`, `acpi_ps_cleanup_scope()`.
- Dependencies/integration: uses generic state objects as scope frames, storing current op, remaining arg list, arg count, `pkg_end`, and `arg_end`. The main parse loop and completion logic rely on these frames.
- Risks: fixed-arg scopes use `ACPI_MAX_PTR` as `arg_end`, while varargs scopes use `pkg_end`; logic bugs here would mis-terminate scopes. Cleanup is manual and required on all exits.
- Study notes: the parser is effectively a stack machine over `union acpi_generic_state`; understanding these frames makes `psloop.c` much easier to follow.
