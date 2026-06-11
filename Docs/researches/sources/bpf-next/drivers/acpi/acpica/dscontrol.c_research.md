# Research: sources/bpf-next/drivers/acpi/acpica/dscontrol.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dscontrol.c`
- Purpose: execution-time handling of AML control opcodes `If`, `Else`, `While`, `Return`, `Breakpoint`, `Break`, `Continue`, and `Noop`.
- Important symbols: `acpi_ds_exec_begin_control_op` and `acpi_ds_exec_end_control_op`; control-state stack objects carry predicate position, loop package end, opcode, and timeout data.
- Dependencies/integration: tightly coupled to walk-state control stacks, result stacks, operand creation/resolution, and debugger/OS breakpoint signaling. `AE_CTRL_*` statuses drive interpreter control flow.
- Risks/study notes: `While` uses timer-based infinite-loop escape logic derived from `acpi_gbl_max_loop_iterations`; `Return` has subtle reference-resolution rules, especially preserving `Index` references; `Break`/`Continue` unwind nested non-while control states until a `While` frame is found.
