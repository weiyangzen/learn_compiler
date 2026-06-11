# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_mh.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_mh.c`
Purpose: xtables match for IPv6 Mobility Header type.

Important symbols/configuration: `mh_mt6` requires non-fragment packets, reads `struct ip6_mh` at `par->thoff`, rejects invalid `ip6mh_proto != IPPROTO_NONE`, and matches header type range with optional inversion; `mh_mt6_check` validates inversion flags; registration pins `proto = IPPROTO_MH`.

Dependencies: Mobility Header definitions from `net/mip6.h`, xtables match API.

Integration role: filtering/policy hook for Mobile IPv6 signaling traffic.

Risks: truncation or invalid payload-proto causes `hotdrop`; no deeper validation of MH subtype-specific lengths here, unlike `mip6.c`’s rawv6 filter.

Study notes: this is a lightweight match layer, not the full mobility protocol validator.
