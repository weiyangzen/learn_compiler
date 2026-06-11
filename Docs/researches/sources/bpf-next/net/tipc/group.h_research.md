# Research: sources/bpf-next/net/tipc/group.h

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/group.h`
- Purpose: public API for TIPC group messaging and membership/flow-control helpers.
- Important symbols/config: creation/deletion, destination enumeration, self-description, congestion predicates, protocol/event receive handlers, and sock-diag export.
- Dependencies/integration: consumed by socket and message-path code that needs to manage group membership and route multicast/group control traffic.
- Risks: API exposes many mutating helpers; callers must preserve ordering between protocol receive, member events, and window updates.
- Study notes: header reflects that group support is tightly coupled to socket receive buffers and xmit queues.
