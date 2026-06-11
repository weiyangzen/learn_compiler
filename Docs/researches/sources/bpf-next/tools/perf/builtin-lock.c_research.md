# Research: sources/bpf-next/tools/perf/builtin-lock.c

Source group: `group-004442-d89392ff9761`
Grouped report: `Docs/researches/groups/group-004442-d89392ff9761_research.md`

## `sources/bpf-next/tools/perf/builtin-lock.c`
- Purpose: implements `perf lock` with classic lock tracing/reporting plus lock contention analysis, including a BPF-backed contention mode.
- Important symbols:
  - `cmd_lock()` dispatches `record`, `report`, `script`, `info`, and `contention`.
  - `thread_stat_findnew*()` and `get_seq()` maintain per-thread/per-lock sequencing state.
  - `report_lock_*` handlers reconstruct lock acquire/contend/release state machines from tracepoints.
  - `report_lock_contention_begin_event()` / `_end_event()` handle contention tracepoints, filters, and callstack-based aggregation.
  - `select_key()`, `setup_output_field()`, and `print_*` functions manage report sorting and formatting.
- Configuration:
  - Aggregation modes are `LOCK_AGGR_ADDR`, `TASK`, `CALLER`, and `CGROUP`; contention mode chooses among them from CLI flags.
  - Optional BPF path is controlled by `--use-bpf` and `HAVE_BPF_SKEL`.
  - CSV output is enabled by `symbol_conf.field_sep`; some separators are rejected in `check_lock_contention_options()`.
  - Filters can target lock type, address/symbol/slab, callstack contents, cgroups, and injected delays.
- Dependencies:
  - Uses perf session machinery, tracepoint handlers, callchain resolution, cgroup helpers, lock-contention BPF support, and lock stats/hash types from included utilities.
  - Offline report mode depends on recorded lock tracepoints; contention mode can also operate from live BPF collection.
- Integration role:
  - Bridges low-level lock trace events into per-lock or per-caller contention summaries and classic lock statistics.
  - `__cmd_record()` auto-selects tracepoints depending on whether legacy lock stat tracepoints are present.
- Risks:
  - Sequence reconstruction is delicate; broken state transitions are tracked in `bad_hist` and can invalidate stats.
  - Caller aggregation hashes callchains; collisions are possible by design.
  - Many global/statics (`session`, `target`, filters, trees) mean command state is not reentrant.
- Study notes:
  - There are really two analyzers here: legacy lock event accounting and contention-focused aggregation.
  - For contention, read `__cmd_contention()` first, then the begin/end handlers, then the print path.
