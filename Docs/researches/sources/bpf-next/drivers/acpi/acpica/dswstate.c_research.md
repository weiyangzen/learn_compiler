# Research: sources/bpf-next/drivers/acpi/acpica/dswstate.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dswstate.c`
- Purpose: walk-state lifecycle plus operand/result stack management for dispatcher execution.
- Important symbols: `acpi_ds_result_push/pop`, static result-frame grow/shrink helpers, `acpi_ds_obj_stack_push/pop/pop_and_delete`, walk-state list helpers, `acpi_ds_create_walk_state`, `acpi_ds_init_aml_walk`, `acpi_ds_delete_walk_state`.
- Dependencies: generic-state stack utilities, parser scope initialization/cleanup, method-data initialization, namespace attachment for method nodes, and callback setup through `acpi_ds_init_callbacks`.
- Integration role: provides the per-walk execution substrate: result frames, operand stack, method/thread linkage, parser state, scope stack, and callback wiring for each pass.
- Risks: strict invariants between `result_count`, `result_size`, and `results` frame presence are enforced and treated as internal errors when violated. `acpi_ds_obj_stack_pop_and_delete` indexes directly into `walk_state->operands[i]`, so callers must ensure `pop_count` matches the logical top layout.
- Study notes: `acpi_ds_init_aml_walk` is the best entry point for understanding how a method execution or table walk becomes fully initialized, including parser bounds, arguments, starting scope, and callback selection.
