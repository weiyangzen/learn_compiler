# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/unavailable-dwarf-piece.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/unavailable-dwarf-piece.c`
Purpose: exercises unavailable-value rendering for DWARF piecewise locations, including bitfields. Important symbols: structs `s` and `t`, labels `foo_start_lbl`, `foo_end_lbl`, `bar_start_lbl`, `bar_end_lbl`, `end`, `dummy`. Dependencies/role: two functions accept composite-by-value arguments with different layouts so GDB can reason about partial availability. Risks/study notes: asm global labels are the precise anchors; the return values are unimportant.
