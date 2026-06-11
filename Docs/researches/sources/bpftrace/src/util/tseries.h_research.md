# Research: sources/bpftrace/src/util/tseries.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/tseries.h`
Declares the time-series reduction helper. It is the bridge between raw map storage and formatter consumption. Study note: the reduced value remains opaque so the normal type formatter can reuse it.
