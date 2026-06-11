# Research: sources/bpf-next/net/ipv6/reassembly.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/reassembly.c`
- Purpose: generic IPv6 fragment reassembly for local delivery, distinct from the conntrack-specific reassembler.
- Important symbols/config: global `inet_frags ip6_frags`; protocol handler `frag_protocol` registered on `IPPROTO_FRAGMENT`; per-net sysctls under `net/ipv6` for fragment thresholds and timeout.
- Integration role: `ipv6_frag_rcv()` is the next-header handler. It validates fragment headers, rejects truncated first fragments per RFC 8200, queues fragments via `ip6_frag_queue()`, and on completion calls `ip6_frag_reasm()` to remove the fragment header, rebuild skb layout, update ECN, stats, and `IP6CB` metadata.
- Dependencies: IPv6 protocol registration (`inet6_add_protocol`), shared fragment queue infrastructure, ICMPv6 parameter-problem generation, per-net fqdir setup.
- Risks/study notes: unlike the conntrack reassembler, this path maintains IPv6 SNMP stats aggressively on each success/failure mode, including overlap failures. `prob_offset` drives RFC-compliant ICMPv6 error reporting for malformed fragment offsets. The separation between generic local-delivery reassembly and netfilter defrag is a key architectural distinction.
