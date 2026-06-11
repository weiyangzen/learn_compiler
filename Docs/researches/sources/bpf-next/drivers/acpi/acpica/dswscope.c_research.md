# Research: sources/bpf-next/drivers/acpi/acpica/dswscope.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dswscope.c`
- Purpose: scope-stack primitives for parse/execution walks.
- Important symbols: `acpi_ds_scope_stack_clear`, `acpi_ds_scope_stack_push`, `acpi_ds_scope_stack_pop`.
- Dependencies: generic-state allocation/push/pop helpers and `walk_state->scope_info/scope_depth`.
- Integration role: all load and execute passes rely on this stack to track the active namespace scope while descending/ascending AML constructs that open scopes.
- Risks: stack underflow and invalid object types are checked, but most correctness depends on callers pushing and popping symmetrically around scope-opening nodes.
- Study notes: the stored frame value is the object type, not just the node pointer; debug output makes scope transitions easier to follow in traces.
