# Research: sources/binutils-gdb/gdbsupport/break-common.h

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/break-common.h`
- Purpose: shared enum for hardware breakpoint/watchpoint access types.
- Important symbols: `enum target_hw_bp_type` with `hw_write`, `hw_read`, `hw_access`, `hw_execute`.
- Dependencies: none visible.
- Integration role: common semantic vocabulary between GDB and gdbserver breakpoint code.
- Risks/study notes: small but ABI-relevant if serialized or matched against target-specific logic.
