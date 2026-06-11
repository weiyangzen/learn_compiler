# Research: sources/bpf-next/tools/perf/builtin-trace.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/builtin-trace.c`
Purpose: implements `perf trace`, covering live tracing, replay from `perf.data`, syscall pretty-printing, optional BPF augmentation, tracepoint handling, page-fault/scheduler extras, and summary/statistics modes.

Important symbols/configuration:
- `struct trace` is the session-wide state holder: event lists, syscall cache, output settings, BTF state, filters, summary knobs, callchain settings, cgroup/uid/pid targeting, and ordered-event buffering.
- `struct syscall_fmt` / `struct syscall_arg_fmt` define syscall-specific argument beautifiers, parsing helpers, masking rules, and metadata like `from_user`, `show_zero`, BTF type cache.
- `struct syscall` caches per-arch syscall metadata from tracefs (`tp_format`, arg count/sizes, aliases, BPF programs, `is_open`, `is_exit`, `use_btf`).
- `struct thread_trace` stores per-thread enter/exit correlation, pending filename substitution, FD-to-path cache, per-thread stats, and dynamic return-value formatter.
- CLI/config plumbing is in `cmd_trace()`, `trace__config()`, and option callbacks such as `trace__parse_events_option`, `trace__parse_summary_mode`, `trace__set_filter_pids_from_option`.

Dependencies:
- Heavy use of perf internals: `evlist`, `evsel`, `machine`, `thread`, `ordered_events`, `parse-events`, callchain and symbol resolution, cgroup targeting, tracepoint format parsing.
- Optional `libbpf`/BTF path for enum/struct decoding and augmented syscall programs.
- Optional `libtraceevent` for generic tracepoint field printing.
- Includes generated and helper beautifiers from `trace/beauty/*`, syscall tables, and augmentation helpers.

Integration role:
- `cmd_trace()` is the builtin entrypoint used by `perf.c`.
- Live mode (`trace__run`) configures events, filters, maps, symbols, workload startup, mmap polling, and shutdown/summary.
- Replay mode (`trace__replay`) reuses the same handlers against recorded data.
- Syscall entry/exit handlers (`trace__sys_enter`, `trace__sys_exit`) are central: they resolve syscall metadata, format arguments/returns, correlate timing, update summaries, and optionally print callchains.
- Generic tracepoints route through `trace__event_handler` plus per-evsel field init.

Risks:
- Very large single translation unit with intertwined CLI, formatting, BPF, filtering, replay, and stats logic; change impact is broad.
- Many heuristics for argument typing (`syscall_arg_fmt__init_array`) and filter expansion; incorrect field/type assumptions can misformat output.
- Augmented-arg handling depends on raw payload layout and alignment; comments note fixed-size/raw-syscall assumptions.
- FD pathname cache validity depends on tracing `close`; code explicitly disables pathname beautification if `close` is not traced.
- BTF paths are best-effort and silently fall back often; output can vary by kernel/BTF availability.

Study notes:
- Read in layers: `cmd_trace` option/setup flow, syscall metadata discovery (`syscall__read_info`), argument formatting (`syscall__scnprintf_args`), then live/replay loops.
- The `syscall_fmts[]` table is the visible syscall-beautifier registry; it is the practical extension point for human-readable syscall output.
- `trace__expand_filter()` is notable: symbolic filter values are converted to numeric values using per-argument `strtoul` resolvers.
