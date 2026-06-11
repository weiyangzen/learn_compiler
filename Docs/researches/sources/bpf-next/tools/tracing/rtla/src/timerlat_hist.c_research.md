# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_hist.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_hist.c`
- Purpose: implements `rtla timerlat hist`, collecting per-CPU timer-latency histograms for IRQ, kernel-thread, and optional user-thread contexts, then printing bucketed data plus summaries.
- Important symbols/config: `timerlat_hist_cpu` stores per-context bucket arrays and min/sum/max/counts; `timerlat_hist_data` stores histogram sizing; `timerlat_hist_parse_args()` defines CLI knobs like `--bucket-size`, `--entries`, `--no-irq`, `--no-summary`, `--with-zeros`, `--bpf-action`, and switches default mode from `TRACING_MODE_BPF` to `TRACING_MODE_MIXED` when auto-analysis or trace output is needed.
- Dependencies/integration: consumes `timerlat.h`, `timerlat_aa.h`, `timerlat_bpf.h`, `common.h`; registers a `ftrace:timerlat` handler via `tep_register_event_handler`; in BPF mode it pulls histogram/summary state via `timerlat_bpf_get_hist_value()` and `timerlat_bpf_get_summary_value()`, and uses common helpers like `common_threshold_handler()`, `should_continue_tracing()`, `osnoise_report_missed_events()`.
- Risks/study notes: histogram arrays are indexed by global `nr_cpus` and assume CPU IDs are valid/offline-safe; summary/header skip logic only checks IRQ/thread counts, so user-only workloads can be hidden if those counts stay zero; `no-index` without `with-zeros` is rejected because zero-row suppression would make output ambiguous; useful entry points for behavior are `timerlat_hist_update()`, `timerlat_hist_bpf_pull_data()`, and `timerlat_print_stats()`.
