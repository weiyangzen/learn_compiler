# Research: sources/bpf-next/drivers/acpi/acpica/psxface.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psxface.c`
- Purpose: parser/execution external interfaces for debug tracing, method execution, and table execution.
- Important symbols: `acpi_debug_trace()`, `acpi_ps_execute_method()`, `acpi_ps_execute_table()`, helper `acpi_ps_update_parameter_list()`.
- Dependencies/integration: bridges evaluation info into walk-state creation (`acpi_ds_create_walk_state`, `acpi_ds_init_aml_walk`), method concurrency (`acpi_ds_begin_method_execution`), parser execution (`acpi_ps_parse_aml`), implicit-return policy, and interpreter locking for table execution.
- Risks: method execution temporarily bumps references on all input parameters, then decrements afterward; leaks or premature frees would show here first. Internal-only methods bypass AML parsing and depend on a direct implementation callback returning state consistently. Table execution may push an initial scope node when loading below root.
- Study notes: this is the topmost parser-facing execution entry. `acpi_ps_execute_method()` makes the runtime model clear: create root parse op, initialize walk state, optionally seed implicit return `0`, then parse/execute AML in one pass.
