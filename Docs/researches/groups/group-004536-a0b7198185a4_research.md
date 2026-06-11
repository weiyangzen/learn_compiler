## `sources/bpf-next/tools/perf/scripts/python/export-to-postgresql.py`
- Purpose: bulk-export `perf script` trace data into a PostgreSQL schema that mirrors perf objects (`samples`, `calls`, `call_paths`, DSOs, symbols, power events, context switches) plus convenience SQL views.
- Important symbols/config: `perf_db_export_mode`, `perf_db_export_calls`, `perf_db_export_callchains`; CLI accepts `<dbname>`, `all|branches`, optional `calls`, `callchains`, `pyside-version-1`. `branches` changes the `samples` table layout and the binary row packing format.
- Dependencies: Qt SQL bindings via `PySide`/`PySide2` for DDL and queries, direct `libpq.so.5` via `ctypes` for `COPY FROM STDIN`, and perf’s Python trace path via `PERF_EXEC_PATH`.
- Integration role: implements the perf Python hook surface (`trace_begin`, `trace_end`, `trace_unhandled`, `synth_data`, table writer functions like `sample_table`, `context_switch_table`). It writes PostgreSQL binary `COPY` files, imports them, then adds PK/FK constraints and indexes.
- Risks: binary `struct.pack()` layouts are tightly coupled to table schemas and PostgreSQL’s binary `COPY` format; any column drift breaks import. SQL strings are mostly concatenated directly, including `dbname`. Cleanup/rollback is partial if creation/import fails.
- Study notes: power/PT sideband decoders are `ptwrite`, `cbr`, `mwait`, `pwre`, `exstop`, `pwrx`. `samples_view`, `calls_view`, and `context_switches_view` are the main reader-facing surfaces. Visible bug: `trace_begin()` calls `call_return_table(...)` whenever `callchains` is enabled, but `call_file` exists only when `calls` is enabled, so `callchains`-only mode is unsafe.

## `sources/bpf-next/tools/perf/scripts/python/export-to-sqlite.py`
- Purpose: SQLite variant of the exporter above; creates nearly the same schema/views, but inserts rows directly with prepared Qt SQL statements instead of PostgreSQL binary `COPY`.
- Important symbols/config: same CLI contract and `perf_db_export_*` flags as the PostgreSQL exporter. SQLite renames `samples.transaction` to `transaction_` because `transaction` is reserved.
- Dependencies: `PySide`/`PySide2` Qt SQL, `PERF_EXEC_PATH` perf trace utilities, and SQLite features such as `PRAGMA journal_mode = OFF` plus large explicit transactions for speed.
- Integration role: same perf trace hooks and per-table writer functions, but `bind_exec()` and prepared `QSqlQuery` objects are the bulk-ingest path. It creates views matching the PostgreSQL viewer contract.
- Risks: no foreign-key build-out after import, so integrity is looser than the PostgreSQL version. All bound values are stringified before insert. `emit_to_hex()` falls back to raw integers on older SQLite without `printf()`, so display behavior varies by SQLite version.
- Study notes: the `branches` fast path in `sample_table()` deliberately skips `period/weight/transaction_/data_src`. `trace_end()` only adds a few indexes and optional `comms.has_calls`. Same visible `callchains`-only bug as PostgreSQL: `trace_begin()` invokes `call_return_table()` even when the `calls` table/query was never created.

## `sources/bpf-next/tools/perf/scripts/python/exported-sql-viewer.py`
- Purpose: full Qt GUI for browsing databases produced by the SQLite/PostgreSQL exporters: call graph, call tree, branch reports, time-chart-by-CPU, arbitrary tables, filtering dialogs, copy/find helpers, and optional branch disassembly.
- Important symbols/config: `DBRef` abstracts SQLite vs PostgreSQL connections and boolean syntax; `Glb` caches DB/disassembly/build-id context; `CallGraphModel`, `CallTreeModel`, `BranchModel`, `SQLAutoTableModel`, `TopCallsModel` drive the main reports; `SwitchGraphWidget` and related graphics classes implement the CPU time chart; `glb_help_text` is the built-in manual.
- Dependencies: heavy `PySide`/`PySide2` QtCore/Gui/Sql/Widgets usage, `libxed` for disassembly, `multiprocessing` + shared memory for background SQL fetch (`SQLFetcher`), `pickle`, `decimal`, and direct filesystem access to perf build-id cache / kcore.
- Integration role: consumer for the schemas/views created by both exporters. It assumes tables like `calls`, `call_paths`, `samples`, `context_switches`, and views like `samples_view` exist and dynamically hides features when a table/column is absent (`IsSelectable` checks).
- Risks: many SQL statements are concatenated from UI values, including raw SQL clauses in dialogs. Async fetching uses a custom ring buffer shared across a process and a QThread; correctness depends on careful head/tail coordination. Large datasets may still stress Qt sorting/searching.
- Study notes: the fetch pipeline is the core implementation detail: a subprocess runs SQL, pickles rows into a shared buffer, and the GUI thread incrementally materializes model items. Disassembly is lazy per branch row and depends on `libxed` plus build-id cache lookup. Visible issues in this file: `CallsMinTime()`/`CallsMaxTime()` join on `threads.thread_id`, but the `threads` table shown earlier exposes `id`; and `Is64Bit()` compares ELF magic against a text string, which is likely wrong under Python 3 bytes semantics.

## `sources/bpf-next/tools/perf/scripts/python/failed-syscalls-by-pid.py`
- Purpose: perf trace script that counts failing syscalls, grouped by `comm`, `pid`, syscall ID, and error return code.
- Important symbols/config: optional single CLI filter interpreted as either PID or command name; `syscalls = autodict()` stores nested counters; hooks are `trace_begin`, `trace_end`, `raw_syscalls__sys_exit`, and compatibility wrapper `syscalls__sys_exit`.
- Dependencies: perf trace utility modules from `PERF_EXEC_PATH`, notably `autodict`, `syscall_name`, and `strerror`.
- Integration role: attaches to syscall-exit events and records only negative `ret` values, then prints a hierarchical summary at trace end.
- Risks: output ordering is only sorted at the errno/count leaf level; command/PID/syscall group order depends on dict iteration. The usage string names a different script (`syscall-counts-by-pid.py`), which is misleading.
- Study notes: the `raw_...` and non-raw hook pair is a compatibility pattern for different perf event naming paths. Counter initialization relies on `autodict()` plus catching `TypeError` on first write.

## `sources/bpf-next/tools/perf/scripts/python/flamegraph.py`
- Purpose: convert perf sample events into a flame graph tree and emit either JSON or self-contained HTML that loads `d3-flame-graph`.
- Important symbols/config: `Node` encodes flame graph tree nodes as `{n,l,v,c}`; `FlameGraphCLI` owns filtering (`--event`), stack construction, template handling, header extraction, and output selection. CLI options include `--format`, `--output`, `--template`, `--colorscheme`, `--allow-download`.
- Dependencies: `argparse`, `json`, `subprocess` (`perf report --header-only`), `urllib.request`, `hashlib`, and a remote/local HTML template for the viewer.
- Integration role: exports `process_event = cli.process_event` and `trace_end = cli.trace_end`, matching perf’s Python callback contract. It works with either callchains or single symbol samples.
- Risks: missing-template flows can become interactive (`input()` prompts), which is bad for noninteractive automation. Template download trusts remote content except for a hard-coded MD5 on the default CDN asset. Node merging keys only on frame name, not `(name, libtype)` or DSO, so same-named frames can collapse.
- Study notes: root children are per `comm` or kernel task bucket; kernel/user classification uses `pid == 0` at the process level and DSO heuristics for frames. Internal node `value` fields are not incremented during traversal, so rendering relies on the consumer handling child aggregation.

## `sources/bpf-next/tools/perf/scripts/python/futex-contention.py`
- Purpose: measure elapsed wait time for `FUTEX_WAIT` operations and summarize contention by `(tid, lock-address)`.
- Important symbols/config: `thread_thislock` and `thread_blocktime` track in-flight waits; `lock_waits` stores accumulated stats via `add_stats`; hooks are `syscalls__sys_enter_futex`, `syscalls__sys_exit_futex`, `trace_begin`, `trace_end`.
- Dependencies: perf trace util `Util` for `FUTEX_CMD_MASK`, `FUTEX_WAIT`, `nsecs`, and `add_stats`.
- Integration role: on futex entry it records wait start time and lock address; on exit it computes elapsed time and folds it into long-lived per-lock stats, then prints min/max/avg/count at end.
- Risks: in-flight state is keyed only by TID, so overlapping/nested futex waits on one thread would overwrite prior state. There is no explicit handling for missing enter/exit pairing beyond membership checks.
- Study notes: this is a direct translation of a SystemTap-style contention probe into perf Python hooks. The output is intentionally aggregated rather than event-by-event.

## `sources/bpf-next/tools/perf/scripts/python/gecko.py`
- Purpose: convert perf samples into Firefox Gecko Profile Format and either save JSON or launch `profiler.firefox.com` against a locally served file.
- Important symbols/config: `Thread` dataclass interns strings, frames, and stacks into Gecko tables; `Frame`, `Stack`, and `Sample` mirror Gecko schema rows; globals like `tid_to_thread`, `CATEGORIES`, `start_time`, and `output_file` hold run state. CLI options: `--user-color`, `--kernel-color`, `--save-only`.
- Dependencies: perf trace utilities (`perf_trace_context`, `Core`), `http.server`, `webbrowser`, `urllib.parse`, `dataclasses`, `typing`, and a local shell call to `uname -op` for `PRODUCT`.
- Integration role: `process_event()` consumes perf events and appends per-thread stack samples; `trace_begin()` optionally starts a local HTTP server; `trace_end()` serializes the final Gecko JSON and writes/serves it.
- Risks: local serving is hard-coded to port `8000`, so port conflicts are likely. The HTTP server thread is started but not explicitly shut down. Category detection is string-heuristic-based (`kallsyms`, `/vmlinux`, `.ko)`), so kernel/user classification is approximate.
- Study notes: stack interning is the core size-reduction mechanism; `_intern_stack()` uses a string key even though the comment describes tuple semantics. If no callchain exists, the exporter falls back to a single `symbol/dso` frame. The browser-launch path writes `gecko_profile.json` into the current directory and opens profiler.firefox.com with a localhost URL.
