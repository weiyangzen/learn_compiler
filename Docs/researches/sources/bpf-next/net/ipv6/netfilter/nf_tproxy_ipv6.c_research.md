# Research: sources/bpf-next/net/ipv6/netfilter/nf_tproxy_ipv6.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nf_tproxy_ipv6.c`
- Purpose: IPv6 transparent proxy helper routines for selecting local addresses and sockets.
- Important symbols/config: `nf_tproxy_laddr6()` chooses a usable local IPv6 address from the ingress device if the user did not supply one. `nf_tproxy_get_sock_v6()` performs listener or established-socket lookup. `nf_tproxy_handle_time_wait6()` upgrades SYNs hitting TIME_WAIT sockets to listeners when possible.
- Integration role: TCP lookups use `inet6_lookup_listener()` or `__inet6_lookup_established()`. UDP lookups use `udp6_lib_lookup()` and then filter by connected/wildcard semantics according to `lookup_type`.
- Dependencies: inet6 hashtables, per-interface IPv6 address lists, TPROXY lookup type enum and TIME_WAIT helpers.
- Risks/study notes: listener lookups intentionally allow wildcard-bound sockets here; comments note later filtering elsewhere for some users. TIME_WAIT handling is TCP-only and only on pure SYN packets.
