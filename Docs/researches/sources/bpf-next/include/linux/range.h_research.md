# Research: sources/bpf-next/include/linux/range.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/range.h`
Small generic inclusive-range utility header. `struct range`, `range_len()`, `range_contains()`, `range_overlaps()`, and the range add/merge/subtract/sort APIs are the main pieces; the main study note is that ranges are inclusive on both ends, so off-by-one errors are easy if callers assume half-open intervals.
