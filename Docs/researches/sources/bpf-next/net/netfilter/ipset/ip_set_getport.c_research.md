# Research: sources/bpf-next/net/netfilter/ipset/ip_set_getport.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_getport.c`
- Purpose: shared helpers to safely extract layer-4 port/type-code information from IPv4/IPv6 skbs, including non-linear buffers.
- Important symbols:
  - `get_port()` handles TCP, SCTP, UDP/UDPLite, ICMP, and ICMPv6 by using `skb_header_pointer()`.
  - `ip_set_get_ip4_port()` validates fragmentation semantics and returns protocol or encoded ICMP type/code.
  - `ip_set_get_ip6_port()` uses `ipv6_skip_exthdr()` and fragment checks before calling `get_port()`.
- Dependencies/integration:
  - Exported for `ipset` consumers such as `bitmap:port`.
  - IPv6 helper is gated by `IS_ENABLED(CONFIG_IP6_NF_IPTABLES)`.
- Risks/constraints:
  - Fragment handling is intentionally conservative; later fragments of TCP/UDP/SCTP/ICMP are rejected because port info is unavailable.
  - Caller must decide whether non-TCP/UDP protocols are meaningful; this helper can return ICMP encodings too.
- Study notes: this is pure packet parsing utility code. It matters for correctness under non-linear skb and fragmented traffic.
