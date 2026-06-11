# Research: sources/bpf-next/drivers/acpi/acpica/psparse.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psparse.c`
- Purpose: top-level parser execution control, including opcode sizing, parse-state transitions, subtree deletion/replacement policy, and nested-method walk management.
- Important symbols: `acpi_ps_get_opcode_size()`, `acpi_ps_peek_opcode()`, `acpi_ps_complete_this_op()`, `acpi_ps_next_parse_state()`, `acpi_ps_parse_aml()`.
- Dependencies/integration: coordinates parser loop (`acpi_ps_parse_loop()`), interpreter method execution state (`acpi_ds_*`, `acpi_ex_*`), thread/walk-state stacks, and implicit return handling. It is the outer control loop for both method execution and table execution.
- Risks: `acpi_ps_complete_this_op()` conditionally replaces completed subtrees with placeholder return-value ops to preserve parent semantics while deleting children; this is subtle and tightly coupled to opcode classes. `acpi_ps_parse_aml()` intentionally continues across nested method calls without recursion, so walk-state stack correctness is critical.
- Study notes: this file is the best place to understand ACPICA’s non-recursive execution model: parse loop returns `AE_CTRL_TRANSFER`, then `acpi_ps_parse_aml()` pushes a new walk state and later restarts the caller.
