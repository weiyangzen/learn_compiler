# Research: sources/bpf-next/include/net/netfilter/ipv4/nf_reject.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/ipv4/nf_reject.h`
Purpose: IPv4 reject/unreach/TCP reset helper declarations. Important symbols are `nf_send_unreach`, `nf_send_reset`, and skb-building helpers for v4 ICMP unreachable and TCP reset responses. Dependencies are IP, ICMP, skb, and generic `nf_reject.h`; integration role is common backend for reject targets/actions. Risks/study notes: hook number and ingress device are part of the API, reflecting routing/context sensitivity.
