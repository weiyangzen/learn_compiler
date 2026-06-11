# Research: sources/bpf-next/net/netfilter/xt_TRACE.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_TRACE.c`
- Purpose: `TRACE` target marking packets for netfilter tracing.
- Key symbols: `trace_tg()` sets `skb->nf_trace = 1`; check/destroy only manage logger refcount.
- Dependencies: logger availability for `NF_LOG_TYPE_LOG`, raw table registrations for IPv4/IPv6.
- Integration role: enables downstream tracing/diagnostics while continuing traversal.
- Risks/study notes: target body is trivial; insertion can still fail if no log backend is available.
