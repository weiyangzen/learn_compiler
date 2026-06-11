# Research: sources/bpftrace/src/util/tseries.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/tseries.cpp`
Implements reduction of time-series bucket values across CPUs by epoch, supporting `none`, `avg`, `max`, `min`, and `sum` aggregation semantics, and returns the latest epoch plus reduced value as `OpaqueValue`. Depends on `SizedType`, `OpaqueValue`, and `TSeriesAggFunc`. Integration role: preprocessing for `tseries_t` map formatting. Risks: layout assumptions are strict (`val`, `meta`, `epoch` triplets), and “none” aggregation uses `meta` as recency/timestamp rather than a count.
