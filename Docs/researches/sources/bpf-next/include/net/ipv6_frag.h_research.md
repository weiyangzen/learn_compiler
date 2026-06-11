# Research: sources/bpf-next/include/net/ipv6_frag.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ipv6_frag.h`
Defines IPv6 defragmentation support structures and inline algorithms around fragment queues, hashing/comparison, expiry, and truncated-upper-header detection. It depends on `inet_frag`, ICMPv6, addrconf, and core IPv6 parsing helpers; integration is with IPv6 reassembly users such as local delivery and conntrack (`enum ip6_defrag_users`). Risks center on timeout/error handling under locks/RCU, queue kill/flush sequencing, and the subtle “first fragment has enough transport header” check; study `ip6frag_expire_frag_queue()` carefully because it mixes queue state, device lookup, ICMP generation, and refcount release.
