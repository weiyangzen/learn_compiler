# Research: sources/bpftrace/src/util/env.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/env.h`
Declares env-var parsing helpers. It exposes a callback-based pattern instead of returning optional values. Study note: callers must expect exceptions rather than `Result` errors here.
