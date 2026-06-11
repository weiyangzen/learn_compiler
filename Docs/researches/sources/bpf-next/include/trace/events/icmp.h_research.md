# Research: sources/bpf-next/include/trace/events/icmp.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/icmp.h`
- Purpose: traces outgoing ICMP generation together with embedded IPv4/UDP endpoint context from the triggering skb.
- Important symbols: single `icmp_send` event records type/code, source/destination IPv4 addresses, optional UDP ports/length, and skb pointer.
- Dependencies/integration: assumes IPv4 via `ip_hdr(skb)` and inspects `udp_hdr(skb)` only if protocol and bounds checks pass. Risk/study note: only UDP inner transport metadata is decoded; other protocols produce zeroed ports/length.
