# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_timestamp.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_timestamp.h`
Purpose: timestamp extension definitions for conntrack entries. Important symbols are `struct nf_conn_tstamp`, lookup/add helpers, and per-net init hook. Dependencies are netns, conntrack core/common/extend; integration role is optional start/stop time recording for flows. Risks/study notes: extension creation is gated by per-net `sysctl_tstamp`, so callers cannot assume timestamps exist even when compiled in.
