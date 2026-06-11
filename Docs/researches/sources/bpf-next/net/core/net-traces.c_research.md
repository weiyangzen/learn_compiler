# Research: sources/bpf-next/net/core/net-traces.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/net-traces.c`
- Purpose: single compilation unit that instantiates and exports networking tracepoints.
- Important symbols/config:
  - `#define CREATE_TRACE_POINTS` before including `trace/events/*` headers causes tracepoint definitions to be emitted here.
  - Exports GPL tracepoints for bridge, page_pool-conditioned events, neighbor events (`neigh_update`, `neigh_timer_handler`, etc.), skb free, NAPI, TCP/UDP, and socket readiness.
- Dependencies:
  - Trace event headers under `trace/events/`, config guards like `CONFIG_BRIDGE` and `CONFIG_PAGE_POOL`.
- Integration role: consolidates tracepoint definitions so other networking units only include declarations; exported symbols allow modules/BPF/tracing infrastructure to hook these points.
- Risks:
  - Mostly build/linkage sensitive rather than algorithmic; misplacing `CREATE_TRACE_POINTS` or duplicate definitions would break tracing.
- Study notes:
  - Neighbor tracepoints exported here line up directly with calls in `neighbour.c`, making this file part of the observability ABI.
