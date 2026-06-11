# Research: sources/bpf-next/tools/perf/util/values.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/values.h`
Declares the `perf_read_values` aggregate structure and its API. Integration role is limited to stat/report-style code that wants to accumulate counts before display. Study note: the structure is not opaque, so callers can inspect it directly but must preserve its allocation invariants.
