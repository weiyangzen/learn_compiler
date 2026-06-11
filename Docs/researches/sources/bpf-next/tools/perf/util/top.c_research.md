# Research: sources/bpf-next/tools/perf/util/top.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/top.c`
Formats the dynamic header line for `perf top` and resets its sampling counters after each refresh. `perf_top__header_snprintf()` computes IRQ/sample rates, host/guest percentages, exact/lost/drop counters, event name, target scope, and CPU selection text, using `record_opts.target` and `evlist` metadata. Dependencies are `perf_top`, `evsel`, `target`, global `perf_guest`, and cpu-map helpers; integration role is purely presentation but tied directly to live-recording state. Risk is mostly formatting correctness and divide-by-zero handling around short refresh windows.
