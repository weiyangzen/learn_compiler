# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_NPT.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_NPT.c`
Purpose: implements stateless IPv6 Network Prefix Translation targets `SNPT` and `DNPT` per RFC 6296.

Important symbols/configuration: `ip6t_npt_checkentry` validates prefix lengths and alignment and precomputes checksum `adjustment`; `ip6t_npt_map_pfx` rewrites prefix bits and adjusts a 16-bit word to preserve transport checksum neutrality; targets `ip6t_snpt_tg` and `ip6t_dnpt_tg` rewrite live packet addresses and embedded bounced IPv6 headers inside ICMPv6 errors.

Dependencies: xtables target registration, IPv6 prefix helpers, checksum helpers, ICMPv6 error detection/sending.

Integration role: a mangle-table target pair for prefix-only address translation without per-flow state.

Risks: checksum-neutral mapping logic is subtle and assumes a usable adjustment slot in the lower 64 bits; returns drop plus ICMP parameter problem if mapping fails; also rewrites nested IPv6 headers in ICMPv6 errors, so malformed assumptions here can break diagnostics.

Study notes: `ip6t_npt_map_pfx` is the core algorithm. Hook restrictions in the target registrations show intended directionality of source vs destination translation.
