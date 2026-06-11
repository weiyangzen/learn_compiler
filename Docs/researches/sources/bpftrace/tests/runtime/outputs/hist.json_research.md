# Research: sources/bpftrace/tests/runtime/outputs/hist.json

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/runtime/outputs/hist.json`
Purpose: expected histogram JSON output for `@hist`. Integration role: validates bucket array schema with `min/max/count` entries. Study note: includes explicit zero-count buckets, so output normalization preserves empty ranges inside non-empty histograms.
