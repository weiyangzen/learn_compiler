# Research: sources/bpf-next/drivers/acpi/acpica/dbxface.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbxface.c`
- Purpose: external AML debugger interface: command-loop entry, breakpoint signaling, single-step control, and debugger lifecycle initialization/termination.
- Important symbols: `acpi_db_start_command`, `acpi_db_signal_break_point`, `acpi_db_single_step`, `acpi_initialize_debugger`, `acpi_terminate_debugger`, `acpi_set_debugger_thread_id`; `ACPI_DISASSEMBLER` enables richer step display.
- Dependencies/integration: sits directly on interpreter execution flow, using `acpi_ex_exit_interpreter`/`acpi_ex_enter_interpreter` around the command loop, global debugger state, OS debugger hooks, and parse objects for opcode display.
- Risks/study notes: single-step logic multiplexes user breakpoints, internal step-over breakpoints, and thread gating; it temporarily nulls `op->common.next` for isolated disassembly output; multithreaded debugger mode depends on OSL synchronization and background command-execution thread setup.
