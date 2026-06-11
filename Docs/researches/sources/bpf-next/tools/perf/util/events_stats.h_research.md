# Research: sources/bpf-next/tools/perf/util/events_stats.h

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/events_stats.h`
Header-only accounting model for event ingestion: `struct events_stats` separates lost events, lost samples, BPF-dropped samples, AUX losses/collisions, unknown IDs, and auxtrace errors, while `struct hists_stats` tracks total periods, latency, and filtered/non-filtered sample counts.  
Study notes/risk: the long comment is the key semantic guide here because it explains why superficially similar counters differ, and the fixed-size arrays depend directly on perf record and auxtrace enum ranges, so ABI growth on those enums requires recompilation.
