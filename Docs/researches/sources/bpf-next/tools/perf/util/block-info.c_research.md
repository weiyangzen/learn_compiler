# Research: sources/bpf-next/tools/perf/util/block-info.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/block-info.c`
- Purpose: builds “program block” reports from annotation/branch cycle histograms and renders them through perf’s HPP/reporting infrastructure.
- Important symbols: `block_info__process_sym()` extracts block entries from `annotation->branch->cycles_hist`; `block_info__create_report()` materializes per-evsel block reports; HPP formatters such as `block_total_cycles_pct_entry()`, `block_range_entry()`, and `block_branch_counter_entry()` define output columns.
- Dependencies: tied to annotation data structures (`symbol__annotation`, `cyc_hist`, branch counters), hist infrastructure, HPP formatting, map/DSO/srcline lookup, and TUI/browser report paths.
- Integration role: converts low-level annotated branch-cycle data into user-facing sorted block reports for `perf report`-style UIs.
- Risks: relies on annotation data being present and populated; `block_range_entry()` toggles `symbol_conf.addr2line_disable_warn` globally; `block_info__process_sym()` uses a static `addr_location`, which is fine for single-threaded reporting but not reentrant.
- Study notes: the core data path is annotation histogram -> `block_info` objects -> synthetic `hist_entry` block view -> HPP renderers.
