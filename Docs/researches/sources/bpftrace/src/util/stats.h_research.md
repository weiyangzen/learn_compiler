# Research: sources/bpftrace/src/util/stats.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/stats.h`
Header-only reducers over `OpaqueValue` arrays for per-CPU sums, min/max-with-validity bits, and stats/average calculation. Integration role: used by map formatting and aggregate handling. Risk: these routines assume exact packed value layouts in map values, especially alternating `(value, set)` or `(total, count)` tuples.
