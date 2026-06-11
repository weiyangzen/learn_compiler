# Research: sources/bpf-next/tools/perf/util/stream.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/stream.c`
- Purpose: extracts and compares the hottest callchain “streams” across evsels/perf data sets, then reports matched and unmatched hot chains.
- Important symbols/config: `evlist__create_streams()` allocates per-evsel stream sets; `init_hot_callchain()` and `evsel_streams__set_hot_cnode()` keep top-N by `cnode->hit`; `evsel_streams__match()` links equivalent hot callchains; reporting is via `evsel_streams__report()`.
- Dependencies/integration: built on `hist_entry.sorted_chain`, callchain helpers (`callchain_total_hits`, `callchain_avg_cycles`, `callchain_cnode_matched`, symbol-name formatting), and evlist/hists sorting.
- Risks/study notes: top-N maintenance is an O(N) replace-min scan, acceptable only because `nr_streams_max` is expected to stay small. Matching logic currently delegates entirely to callchain matching, so any equivalence-policy change belongs there.
