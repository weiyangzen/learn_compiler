# Research: sources/bpf-next/tools/perf/scripts/python/export-to-sqlite.py

Source group: `group-004536-a0b7198185a4`
Grouped report: `Docs/researches/groups/group-004536-a0b7198185a4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/export-to-sqlite.py`
- Purpose: SQLite variant of the exporter above; creates nearly the same schema/views, but inserts rows directly with prepared Qt SQL statements instead of PostgreSQL binary `COPY`.
- Important symbols/config: same CLI contract and `perf_db_export_*` flags as the PostgreSQL exporter. SQLite renames `samples.transaction` to `transaction_` because `transaction` is reserved.
- Dependencies: `PySide`/`PySide2` Qt SQL, `PERF_EXEC_PATH` perf trace utilities, and SQLite features such as `PRAGMA journal_mode = OFF` plus large explicit transactions for speed.
- Integration role: same perf trace hooks and per-table writer functions, but `bind_exec()` and prepared `QSqlQuery` objects are the bulk-ingest path. It creates views matching the PostgreSQL viewer contract.
- Risks: no foreign-key build-out after import, so integrity is looser than the PostgreSQL version. All bound values are stringified before insert. `emit_to_hex()` falls back to raw integers on older SQLite without `printf()`, so display behavior varies by SQLite version.
- Study notes: the `branches` fast path in `sample_table()` deliberately skips `period/weight/transaction_/data_src`. `trace_end()` only adds a few indexes and optional `comms.has_calls`. Same visible `callchains`-only bug as PostgreSQL: `trace_begin()` invokes `call_return_table()` even when the `calls` table/query was never created.
