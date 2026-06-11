# Research: sources/bpf-next/kernel/trace/trace_kdb.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_kdb.c`
Purpose: adds a KDB command, `ftdump`, to dump ftrace ring-buffer contents while in debugger context.

Important symbols/configuration: static iterator `iter`, per-CPU `buffer_iter[]`, `ftrace_dump_buf()`, `kdb_ftdump()`, and command table entry `ftdump_cmd`. Uses `TRACE_FILE_LAT_FMT` formatting and supports optional skip-count and CPU selection.

Dependencies: KDB/KGDB APIs, `trace.h`, `trace_output.h`, ring-buffer read iterators, and trace iterator helpers such as `trace_find_next_entry_inc()` and `print_trace_line()`.

Integration role: temporarily disables tracing around the dump via `tracer_tracing_disable()/enable()`, resets the global iterator, and reads either all CPUs or one selected CPU from the live trace buffer.

Risks: explicitly clears `TRACE_ITER(SYM_USEROBJ)` to avoid user-memory lookups in panic/debug contexts. Argument parsing is slightly non-obvious because `argc` includes the command token while `argv[1]`/`argv[2]` are used for optional parameters.

Study notes: negative `skip_entries` means “show only the last N entries” by first computing total entries; cleanup always finishes per-CPU ring-buffer readers before returning.
