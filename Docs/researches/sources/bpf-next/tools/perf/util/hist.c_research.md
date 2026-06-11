# Research: sources/bpf-next/tools/perf/util/hist.c

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/hist.c`
- Purpose: main histogram engine for perf reports. It builds `hist_entry` objects from samples, merges/collapses them, handles hierarchy/callchains/memory and branch special cases, filters/resorts output trees, and tracks statistics/column widths.
- Important symbols/config: core flows are `hists__add_entry*()`, `hist_entry_iter__add()`, `hists__collapse_resort()`, `output_resort()`, and `hist_entry__cmp/sort/collapse()`. The file manages three RB-tree views: ingest (`entries_in`), collapsed (`entries_collapsed`), and output (`entries`), plus hierarchy child trees and optional callchain trees.
- Dependencies/integration: tightly coupled to `evsel`, `perf_sample`, `addr_location`, callchain code, branch/mem resolution, TUI/browser output, HPP column formatting, and global `symbol_conf` behavior flags.
- Risks: ownership is intricate: hist entries clone maps/threads/branch/mem/raw/srcline state, and later filtering/hierarchy propagation mutates aggregated stats in place. Recursive hierarchy delete/resort paths and decay/filter recomputation are correctness-sensitive and easy to regress.
- Study notes: the iterator strategy objects (`hist_iter_normal`, `hist_iter_branch`, `hist_iter_mem`, `hist_iter_cumulative`) are the cleanest entry point. After that, learn the difference between `cmp`, `collapse`, and `sort`, then how filters interact with non-hierarchical vs hierarchical reports.
