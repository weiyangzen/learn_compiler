# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_ecache.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_ecache.h`
Purpose: event-cache extension and notifier API for conntrack/expectation events. Important symbols are `struct nf_conntrack_ecache`, event item/notifier structs, config-gated register/unregister/deliver/report helpers, event-cache setters, and per-net ecache lifecycle APIs. Dependencies are conntrack, expectations, netns, extensions, and optional timestamps; integration role is deferred/coalesced event delivery to listeners such as ctnetlink. Risks/study notes: almost everything is `CONFIG_NF_CONNTRACK_EVENTS` dependent; cached timestamp semantics intentionally record first cached event, not last.
