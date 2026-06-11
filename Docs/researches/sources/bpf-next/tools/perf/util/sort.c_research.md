# Research: sources/bpf-next/tools/perf/util/sort.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/sort.c`
- Purpose: central registry and implementation of `perf` histogram sort/output dimensions. It defines per-column compare, collapse, render, filter, and init hooks, then wires them into `perf_hpp_list` setup for `--sort` and `--fields`.
- Important symbols/config: global defaults such as `default_sort_order`, `default_mem_sort_order`, `sort_order`, `field_order`, `sort__mode`, `chk_double_cl`, `parent_pattern`; core types are `struct sort_entry`, `struct sort_dimension`, `struct hpp_dimension`, `struct hpp_sort_entry`; tables `common_sort_dimensions`, `bstack_sort_dimensions`, `memory_sort_dimensions`, `hpp_sort_dimensions` drive token-to-column resolution.
- Dependencies/integration: heavily coupled to `hist_entry`, `hists`, `perf_hpp_fmt/list`, `evlist/evsel`, symbol/DSO/map layers, branch-stack data, memory latency metadata, tracepoint pretty-printing via `libtraceevent`, and srcline/type annotation helpers. `setup_sorting()` is the main integration point that parses user sort/field strings, adds defaults, allocates HPP columns, and appends sort keys/output fields.
- Risks/study notes: this file mixes UI policy, parsing, and data formatting, so behavior changes can ripple widely. Many comparators subtract unsigned fields into signed results, which is simple but worth checking for overflow/ordering edge cases. Several paths lazily allocate/cache strings (`srcline`, trace output, dynamic field strings), so lifecycle and repeated-call cost matter. Branch/memory/tracepoint keys are mode-gated; invalid combinations deliberately fail during setup.
