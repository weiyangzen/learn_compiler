# Research: sources/bpf-next/net/ipv6/netfilter/nf_socket_ipv6.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nf_socket_ipv6.c`
- Purpose: IPv6 socket lookup support for netfilter socket matching / transparent proxy related logic.
- Important symbols/config: `nf_sk_lookup_slow_v6()` is the exported slow-path lookup. It handles direct TCP/UDP packets and ICMPv6 errors quoting inner transport headers.
- Integration role: parses the packet transport header, extracts 4-tuple or quoted inner 4-tuple, optionally rewrites destination lookup keys using conntrack original-direction tuple when handling NATed replies, then queries `inet6_lookup()` or `udp6_lib_lookup()`.
- Dependencies: IPv6 header walkers (`ipv6_find_hdr`, `ipv6_skip_exthdr`), conntrack tuple/state access, TCP/UDP socket lookup tables.
- Risks/study notes: fragment-containing packets are rejected (`fragoff` nonzero). ICMPv6 handling is partial by design: only error messages with quoted TCP/UDP packets are used for socket lookup.
