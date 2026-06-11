# Research: sources/bpf-next/include/net/netfilter/ipv6/nf_reject.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/ipv6/nf_reject.h`
Purpose: IPv6 reject/reset helper declarations. Important symbols are `nf_send_unreach6`, `nf_send_reset6`, and skb constructors for v6 TCP reset and ICMPv6 unreachable replies. Dependencies include ICMPv6 and generic reject helpers; integration role is shared support for IPv6 reject actions.
