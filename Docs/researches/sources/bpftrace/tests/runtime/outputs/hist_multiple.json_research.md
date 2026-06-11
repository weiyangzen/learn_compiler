# Research: sources/bpftrace/tests/runtime/outputs/hist_multiple.json

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/runtime/outputs/hist_multiple.json`
Purpose: expected keyed histogram output with separate series for `"bpftrace"` and `"curl"`. Study note: verifies mixed bucket starts, including a negative/open bucket (`"max": -1` without `min`), and keyed histogram object layout.
