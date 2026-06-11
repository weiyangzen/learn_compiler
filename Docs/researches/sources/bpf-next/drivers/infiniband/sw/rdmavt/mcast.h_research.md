# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/mcast.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mcast.h`
Purpose: prototypes for the `rdmavt` multicast helpers.

Important symbols: init, attach, detach, and tree-empty queries.

Dependencies/integration: included wherever the transport library manages multicast state.

Risks/study notes: small API; the concurrency model is entirely in `mcast.c`.
