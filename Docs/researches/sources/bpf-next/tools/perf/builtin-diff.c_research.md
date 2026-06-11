# Research: sources/bpf-next/tools/perf/builtin-diff.c

Source group: `group-004441-a214a0daa8d2`
Grouped report: `Docs/researches/groups/group-004441-a214a0daa8d2_research.md`

## `sources/bpf-next/tools/perf/builtin-diff.c`
- Purpose: implements `perf diff`, comparing one baseline perf data file against one or more peers by building `hists` per matching `evsel`, pairing entries, precomputing a chosen diff metric, then printing custom HPP columns.
- Important symbols/config:
  - `struct perf_diff` carries time-range filtering, branch-stack capability, and `--stream` mode.
  - `struct data__file` bundles each input file’s `perf_session`, `perf_data`, matched `hists`, optional `evlist_streams`, and per-column `diff_hpp_fmt`.
  - Compute modes are global: `COMPUTE_DELTA`, `RATIO`, `WEIGHTED_DIFF`, `DELTA_ABS`, `CYCLES`, plus internal `COMPUTE_STREAM`; `setup_compute()` parses `-c/--compute`, including `wdiff:w1,w2`.
  - Output/UI is driven by custom HPP formatters registered in `ui_init()` via `data__hpp_register()`.
- Dependencies/integration:
  - Heavy integration with perf core objects: `perf_session`, `evlist`/`evsel`, `hists`, symbol/srcline resolution, block-level cycle accounting, branch-stack presence checks, and time-range parsing.
  - `cmd_diff()` configures a `perf_tool` sample callback (`diff__process_sample_event`) and reuses standard event processors for mmap/comm/fork/exit/etc.
  - `COMPUTE_CYCLES` and `COMPUTE_STREAM` require all files to advertise `HEADER_BRANCH_STACK`.
- Control flow:
  - `data_init()` chooses default inputs (`perf.data.old`, `perf.data`) or arbitrary file list.
  - `__cmd_diff()` opens each session, optionally parses time and CPU filters, processes events, collapses hists, and dispatches either normal diff (`data_process`) or hot-stream comparison (`stream_process`).
  - `hists__precompute()` is the key metric materialization step; it also builds per-block sub-hists for cycle diffs.
- Risks:
  - Many globals (`compute`, `sort_compute`, `show_period`, `pdiff`) make behavior cross-coupled and hard to reason about.
  - Several paths assume branch stacks, valid pairs, and matching evsels; missing matches silently reduce output.
  - Sorting/comparison logic is split across “baseline vs pair” and “index sort” helpers; easy place for ordering bugs.
  - `__hpp__color_compare()` has width-formatting oddities (`"%%14ld"` with computed width) worth double-checking.
- Study notes:
  - Read in this order: `cmd_diff()` -> `__cmd_diff()` -> `diff__process_sample_event()` -> `data_process()` -> `hists__precompute()` -> HPP callbacks.
  - Distinguish “baseline hist entry” from “pair entry”: most computed values live in `pair->diff`.
