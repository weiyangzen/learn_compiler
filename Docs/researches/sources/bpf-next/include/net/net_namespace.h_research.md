# Research: sources/bpf-next/include/net/net_namespace.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/net_namespace.h`
Purpose: master definition of `struct net` and network-namespace lifecycle APIs. Important symbols are the very large `struct net` with per-subsystem embedded namespace state, namespace refcount/tracker helpers, iteration macros, pernet registration APIs, sysctl helpers, route-genid bumpers, `possible_net_t`, and config-dependent reference semantics. Dependencies are extensive across nearly every networking subsystem and namespace support; integration role is foundational infrastructure every network stack component depends on. Risks/study notes: many members are config-conditional, so offsets/layout vary across builds; reference tracking has separate refcounted vs non-refcounted trackers; pernet init/exit rules are explicitly subtle and concurrency-sensitive.
