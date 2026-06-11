# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_acct.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_acct.h`
Purpose: accounting extension definitions for conntrack entries. Important symbols are `nf_conn_counter`, `nf_conn_acct`, lookup/add/update helpers, config-gated enablement tests, and per-net init. Dependencies are netns, conntrack core, and extension framework; integration role is optional per-direction packet/byte accounting stored as an extension. Risks/study notes: extension creation is suppressed by per-net `sysctl_acct`; callers must accept `NULL` even when accounting code is compiled in.
