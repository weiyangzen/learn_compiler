# Research: sources/binutils-gdb/gdb/mi/mi-cmd-var.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-var.c`
- Purpose: implements MI varobj commands: create/delete, formatting, evaluation, updates, child listing, attributes, visualizers, freezing, assignment, and update ranges.
- Important symbols/config: `print_varobj`, `mi_print_value_p`, `mi_simple_type_p`, `varobj_update_one`; command handlers cover the whole varobj API surface (`mi_cmd_var_create`, `mi_cmd_var_update`, etc.).
- Dependencies: varobj subsystem, MI print parsing, thread/inferior state, UI output, language/value printing.
- Integration role: primary MI stateful variable-inspection interface used by frontends for expandable watches.
- Risks: semantics depend on thread stopped/running state for updates; `-var-update` has special `*`/`@` handling and implicit child recursion; display of values/types varies with `PRINT_*` and dynamic varobjs; assignment suppresses memory-change notifications intentionally.
- Study notes: `varobj_update_one` is the most important path to study because it shapes frontend refresh behavior, including `in_scope`, type changes, new children, and `has_more`.
