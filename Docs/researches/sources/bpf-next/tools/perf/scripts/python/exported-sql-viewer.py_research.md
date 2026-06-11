# Research: sources/bpf-next/tools/perf/scripts/python/exported-sql-viewer.py

Source group: `group-004536-a0b7198185a4`
Grouped report: `Docs/researches/groups/group-004536-a0b7198185a4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/exported-sql-viewer.py`
- Purpose: full Qt GUI for browsing databases produced by the SQLite/PostgreSQL exporters: call graph, call tree, branch reports, time-chart-by-CPU, arbitrary tables, filtering dialogs, copy/find helpers, and optional branch disassembly.
- Important symbols/config: `DBRef` abstracts SQLite vs PostgreSQL connections and boolean syntax; `Glb` caches DB/disassembly/build-id context; `CallGraphModel`, `CallTreeModel`, `BranchModel`, `SQLAutoTableModel`, `TopCallsModel` drive the main reports; `SwitchGraphWidget` and related graphics classes implement the CPU time chart; `glb_help_text` is the built-in manual.
- Dependencies: heavy `PySide`/`PySide2` QtCore/Gui/Sql/Widgets usage, `libxed` for disassembly, `multiprocessing` + shared memory for background SQL fetch (`SQLFetcher`), `pickle`, `decimal`, and direct filesystem access to perf build-id cache / kcore.
- Integration role: consumer for the schemas/views created by both exporters. It assumes tables like `calls`, `call_paths`, `samples`, `context_switches`, and views like `samples_view` exist and dynamically hides features when a table/column is absent (`IsSelectable` checks).
- Risks: many SQL statements are concatenated from UI values, including raw SQL clauses in dialogs. Async fetching uses a custom ring buffer shared across a process and a QThread; correctness depends on careful head/tail coordination. Large datasets may still stress Qt sorting/searching.
- Study notes: the fetch pipeline is the core implementation detail: a subprocess runs SQL, pickles rows into a shared buffer, and the GUI thread incrementally materializes model items. Disassembly is lazy per branch row and depends on `libxed` plus build-id cache lookup. Visible issues in this file: `CallsMinTime()`/`CallsMaxTime()` join on `threads.thread_id`, but the `threads` table shown earlier exposes `id`; and `Is64Bit()` compares ELF magic against a text string, which is likely wrong under Python 3 bytes semantics.
