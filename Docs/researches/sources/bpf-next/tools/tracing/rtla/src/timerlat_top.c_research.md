# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_top.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_top.c`
- Purpose: implements `rtla timerlat top`, a live per-CPU summary view showing current/min/avg/max timer latency for IRQ/thread/user contexts instead of histogram buckets.
- Important symbols/config: `timerlat_top_cpu` tracks `cur_*`, `min_*`, `sum_*`, `max_*`, and counts; `timerlat_top_parse_args()` adds `--quiet` and `--aa-only` in addition to shared timerlat options, defaults to BPF mode, and enables pretty ANSI output on TTYs unless quiet.
- Dependencies/integration: same timerlat/common stack as histogram mode; tracefs mode uses `top_main_loop(tool)`, BPF mode uses `timerlat_top_bpf_main_loop()` and `timerlat_top_bpf_pull_data()` against timerlat BPF summary maps (`SUMMARY_CURRENT`, `COUNT`, `MIN`, `MAX`, `SUM`); output goes through `trace_seq`.
- Risks/study notes: display suppression also keys off IRQ/thread counts, so user-only data may not print; `aa_only` bypasses event parsing and only waits for stop conditions, so research into threshold behavior should include `common_threshold_handler()` and analyzer code outside this file; `timerlat_top_print_sum()` compresses total count into mantissa/exponent form (`ALL #... eN`), which is presentation logic, not raw data.
