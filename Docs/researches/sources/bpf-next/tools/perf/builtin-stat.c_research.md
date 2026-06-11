# Research: sources/bpf-next/tools/perf/builtin-stat.c

Source group: `group-004445-7f929a6dda50`
Grouped report: `Docs/researches/groups/group-004445-7f929a6dda50_research.md`

## `sources/bpf-next/tools/perf/builtin-stat.c`
- Purpose: implements `perf stat`, including live counting, interval printing, repeat runs, `record`/`report` subcommands, metric-group expansion, BPF-backed counters, and aggregation by CPU topology.
- Important symbols/configuration: global `evsel_list`, `target`, and `stat_config` drive most behavior; `struct perf_stat` carries record/report session state; `opt_aggr_mode_to_aggr_mode`, `perf_stat_init_aggr_mode`, and the `aggr_mode__get_*` helpers map CLI aggregation flags onto CPU/cache/socket/thread grouping; `add_default_events()` injects default, topdown, transaction, or SMI metric groups when explicit events are absent.
- Counter lifecycle: `__run_perf_stat()` prepares workload execution, loads BPF counters, opens perf events via `create_perf_stat_counter()`, enables/disables them, dispatches interval/control-fd events, reads counts with `read_counters()`, and post-processes via `perf_stat_process_counter`, `perf_stat_merge_counters`, and `perf_stat_process_percore`.
- Record/report integration: `process_synthesized_event()` writes synthesized stat records into `perf.data`; `__cmd_record()` sets up a write session and feature bits; `__cmd_report()` replays `PERF_RECORD_STAT*` data by wiring `perf_tool` callbacks like `process_stat_config_event()` and `process_stat_round_event()`.
- Dependencies: heavy coupling to perf core abstractions (`evlist`, `evsel`, `perf_session`, `perf_tool`, `metricgroup`, `target`, `bpf_counter`, topology/cache helpers, synthetic-events code) and to kernel/sysfs interfaces such as `freeze_on_smi` and `/proc`.
- Risks: many control paths are stateful and order-sensitive; mixed BPF/non-BPF/tool counters rely on read ordering for correct enabled-time math; weak-group reopening is subtle and easy to regress; signal/workload teardown races are explicitly guarded but still complex; cache aggregation depends on sysfs topology data quality; visible excerpt contains two `static struct perf_stat perf_stat` definitions, which would be a duplicate-definition issue if literal.
- Study notes: read this file in phases: CLI parsing in `cmd_stat()`, event selection in `add_default_events()`, aggregation setup, then the run loop in `__run_perf_stat()`. The file’s core value is orchestration, not low-level counting logic; most math and printing live in util-layer helpers.
