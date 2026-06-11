# Research: sources/binutils-gdb/gdb/progspace-and-thread.c

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/progspace-and-thread.c`
Purpose: helper to switch GDB’s full selection context to a program space plus an appropriate thread/inferior.

Important symbols/configuration: `switch_to_program_space_and_thread(program_space *pspace)` finds the inferior for a program space, prefers a live thread if the inferior has a PID, otherwise falls back to `switch_to_inferior_no_thread`.

Dependencies/integration: relies on `find_inferior_for_program_space`, `any_live_thread_of_inferior`, `switch_to_thread`, and `switch_to_inferior_no_thread`.

Risks/study notes: assumes `find_inferior_for_program_space` succeeds (`gdb_assert`). This is a context-selection helper, not a discovery layer.
