# Research: sources/binutils-gdb/sim/common/hw-main.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-main.h`
- Purpose: umbrella header for the common hardware subsystem.
- Important symbols: includes all major hardware headers, defines `hw_descriptor`, declares `do_hw_attach_regs`, `HW_IO_EOF`, `HW_IO_NOT_READY`, and the `do_hw_poll_read` interface.
- Dependencies/integration: this is the standard include for simulator device models such as `dv-glue.c` and `dv-pal.c`.
- Risks/study notes: `do_hw_poll_read` is only declared here in the provided subset, so its behavior must be learned elsewhere if you need the console-input path.
