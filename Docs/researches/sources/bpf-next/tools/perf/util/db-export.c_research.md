# Research: sources/bpf-next/tools/perf/util/db-export.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/db-export.c`
- Purpose: generic object-ID assignment and export orchestration for sending perf analysis data into a database-like sink.
- Important symbols/config:
  - `db_export__*` functions assign monotonically increasing DB IDs to evsels, machines, threads, comms, DSOs, symbols, samples, call paths, and context switches.
  - Callback hooks in `struct db_export` are invoked after IDs are assigned.
  - `db_ids_from_al()` exports DSO/symbol identity from an `addr_location`, synthesizing an `"unknown"` symbol if necessary.
  - `call_path_from_sample()` reconstructs a call path tree from a resolved sample callchain.
  - `db_export__sample()` is the main sample-export coordinator; `db_export__switch()` handles context-switch exports.
- Dependencies:
  - perf object model (`evsel`, `thread`, `machine`, `comm`, `dso`, `symbol`, `addr_location`).
  - callchain/call-path/call-return and thread-stack processors.
- Integration role: abstraction layer for SQL/DB exporters so they can receive normalized object rows with stable IDs and relationships.
- Risks:
  - Export order matters: threads, comms, and main-thread relationships are carefully staged to preserve referential integrity.
  - Mutating symbols by inserting an `"unknown"` symbol into a DSO is a side effect that downstream code must tolerate.
  - Callchain export temporarily overwrites global `callchain_param.order`; this is restored, but it is still shared mutable state.
- Study notes:
  - Distinguish `comm` vs `exec_comm`: the latter groups threads by current executable, not just current thread name.
  - Branch-type export includes synthetic “trace begin / …” and “… / trace end” variants.
