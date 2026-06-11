# Research: sources/bpf-next/drivers/md/dm-ps-service-time.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-ps-service-time.c`
- Purpose: throughput-oriented multipath selector estimating path cost as `(in_flight_size + incoming) / relative_throughput`.
- Important symbols: `relative_throughput` is the static per-path weight; `in_flight_size` tracks total outstanding bytes; `st_compare_load()` implements the service-time comparison with overflow avoidance; `st_start_io()`/`st_end_io()` update in-flight byte totals.
- Dependencies: DM path-selector API, atomics, list/spinlock primitives.
- Integration role: middle ground between queue-length and historical-service-time: it is dynamic with respect to outstanding load, but uses configured throughput weights instead of learned latency history.
- Risks: static `relative_throughput` must be tuned externally; bad values skew selection. Arithmetic explicitly guards against overflow only after a threshold shift, so extreme loads still deserve attention. Paths with `relative_throughput == 0` are effectively deprioritized unless alternatives are equally unusable.
- Study notes: selection is size-aware, unlike `queue-length`, because it counts bytes rather than request count.
