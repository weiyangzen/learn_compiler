# Research: sources/bpf-next/include/net/dst_ops.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dst_ops.h`
Purpose: vtable and accounting helpers for destination-cache families. Important symbols: `struct dst_ops` with GC/check/MTU/metric/neigh/update hooks, `kmem_cachep`, and per-CPU entry-counter helpers. Dependencies/integration: instantiated by route-family implementations and consumed via `dst_entry->ops`. Risks/study notes: entry counters must be explicitly initialized/destroyed; the ops contract is large enough that partial implementations need consistent defaults elsewhere.
