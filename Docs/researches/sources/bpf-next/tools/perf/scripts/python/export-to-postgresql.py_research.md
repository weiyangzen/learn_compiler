# Research: sources/bpf-next/tools/perf/scripts/python/export-to-postgresql.py

Source group: `group-004536-a0b7198185a4`
Grouped report: `Docs/researches/groups/group-004536-a0b7198185a4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/export-to-postgresql.py`
- Purpose: bulk-export `perf script` trace data into a PostgreSQL schema that mirrors perf objects (`samples`, `calls`, `call_paths`, DSOs, symbols, power events, context switches) plus convenience SQL views.
- Important symbols/config: `perf_db_export_mode`, `perf_db_export_calls`, `perf_db_export_callchains`; CLI accepts `<dbname>`, `all|branches`, optional `calls`, `callchains`, `pyside-version-1`. `branches` changes the `samples` table layout and the binary row packing format.
- Dependencies: Qt SQL bindings via `PySide`/`PySide2` for DDL and queries, direct `libpq.so.5` via `ctypes` for `COPY FROM STDIN`, and perf’s Python trace path via `PERF_EXEC_PATH`.
- Integration role: implements the perf Python hook surface (`trace_begin`, `trace_end`, `trace_unhandled`, `synth_data`, table writer functions like `sample_table`, `context_switch_table`). It writes PostgreSQL binary `COPY` files, imports them, then adds PK/FK constraints and indexes.
- Risks: binary `struct.pack()` layouts are tightly coupled to table schemas and PostgreSQL’s binary `COPY` format; any column drift breaks import. SQL strings are mostly concatenated directly, including `dbname`. Cleanup/rollback is partial if creation/import fails.
- Study notes: power/PT sideband decoders are `ptwrite`, `cbr`, `mwait`, `pwre`, `exstop`, `pwrx`. `samples_view`, `calls_view`, and `context_switches_view` are the main reader-facing surfaces. Visible bug: `trace_begin()` calls `call_return_table(...)` whenever `callchains` is enabled, but `call_file` exists only when `calls` is enabled, so `callchains`-only mode is unsafe.
