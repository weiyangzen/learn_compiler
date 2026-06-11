# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_core.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_core.h`
Purpose: declarations for conntrack core processing and lifecycle shared by standalone and compatibility users. Important symbols are `nf_conntrack_in`, net init/cleanup functions, tuple inversion/find/confirm APIs, lock globals, timeout/status mutators, and `nf_conntrack_confirm()` inline wrapper that also flushes cached events. Dependencies include netfilter, conntrack core/ecache/L4proto headers; integration role is the operational center around which packet tracking, hash insertion, and event delivery revolve. Risks/study notes: confirm path may replace `skb_nfct`; lock usage is explicit with shared lock arrays and expectation lock assertions.
