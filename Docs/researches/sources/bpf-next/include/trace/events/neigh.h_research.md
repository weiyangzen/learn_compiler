# Research: sources/bpf-next/include/trace/events/neigh.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/neigh.h`
- Purpose: traces neighbour-table creation, updates, timer/send completion, and cleanup.
- Important symbols: `neigh_create`, `neigh_update`, and shared `neigh__update` class for done/timer/send/cleanup events; symbolic `neigh_state_str()` decodes NUD state.
- Dependencies/integration: depends on neighbour core, IPv4/IPv6 address handling, device addressing, and refcount state.
- Risk/study note: it captures rich state snapshots including MAC, primary key, timestamps, and refcount; consumers must interpret IPv4 vs IPv6 fields based on `family`.
