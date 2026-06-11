# Research: sources/elfutils/tests/backtrace-data.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/backtrace-data.c`
- Purpose: tests unwinding through a custom `Dwfl_Thread_Callbacks` implementation rather than the stock Linux proc attach path.
- Important symbols: `memory_read` via `PTRACE_PEEKDATA`, `maps_lookup`/`report_module` for ad hoc module discovery, `set_initial_registers` for x86_64 register seeding, `callbacks` table, `frame_callback`/`thread_callback`.
- Dependencies: x86_64 Linux only, `ptrace`, `/proc/<pid>/maps`, `libdwfl` thread/frame APIs.
- Integration role: validates that DWFL can unwind correctly when the caller supplies thread-state callbacks, which matters for embedders/debuggers using custom transports.
- Risks: architecture hard-coded (`user_regs_struct` → DWARF regs 0..16); module reporting intentionally violates the documented report-begin/report-end phase discipline, relying on current implementation tolerance.
- Study notes: the custom callback vector is the point; compare with standard proc-based tests to see what minimal services the unwinder actually requires.
