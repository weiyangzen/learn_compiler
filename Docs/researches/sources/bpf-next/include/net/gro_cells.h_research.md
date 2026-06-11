# Research: sources/bpf-next/include/net/gro_cells.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/gro_cells.h`
- Purpose: per-CPU GRO cell abstraction for devices needing deferred/serialized GRO handoff.
- Important symbols: `struct gro_cells` holding per-CPU `gro_cell` storage and the lifecycle/receive API.
- Dependencies/integration: depends on `net_device`, `sk_buff`, and percpu allocation; implementation is elsewhere.
- Risks/study notes: header is intentionally thin; study together with implementation to understand queueing and teardown guarantees.
