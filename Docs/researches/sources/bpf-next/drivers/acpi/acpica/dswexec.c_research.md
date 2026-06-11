# Research: sources/bpf-next/drivers/acpi/acpica/dswexec.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dswexec.c`
- Purpose: main execution-phase parse-walk callbacks; dispatches AML ops to interpreter handlers, handles method calls, predicates, and execution-time namespace actions.
- Important symbols: dispatch table `acpi_gbl_op_type_dispatch`, `acpi_ds_get_predicate_value`, `acpi_ds_exec_begin_op`, `acpi_ds_exec_end_op`.
- Dependencies: relies on load-pass callbacks (`acpi_ds_load2_begin_op/end_op`) for shared namespace work, operand helpers from `dsutils.c`, result-stack helpers from `dswstate.c`, and interpreter opcode executors such as `acpi_ex_opcode_*`.
- Integration role: `acpi_ds_exec_begin_op` prepares scope/control-state context on descent; `acpi_ds_exec_end_op` evaluates arguments, resolves operands, calls the right executor, handles special AML object classes, and converts finished results into predicate decisions or result-stack entries.
- Risks: control-flow correctness depends on `walk_state->control_state` transitions. Method-call handling returns `AE_CTRL_TRANSFER` without normal cleanup because the current walk must be preempted. There are targeted compatibility hacks, e.g. treating `Store(LocalX, LocalX)` on uninitialized locals as a no-op.
- Study notes: separate the execution paths by opcode class/type. `AML_TYPE_METHOD_CALL`, `AML_TYPE_CREATE_OBJECT`, and predicate completion each have bespoke behavior not shared with generic execute-class ops.
