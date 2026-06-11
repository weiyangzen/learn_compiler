# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_rt.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_rt.c`
Purpose: xtables match for IPv6 Routing Header fields, especially Routing Header Type 0 style address lists.

Important symbols/configuration: `rt_mt6` locates `NEXTHDR_ROUTING`, checks `segments_left`, optional total header length, routing type, reserved field, and address list constraints; supports strict and “non-strict first” modes via `IP6T_RT_FST` / `IP6T_RT_FST_NSTRICT`; `rt_mt6_check` validates inversion flags, address count, and requires `--rt-type 0` when RT0-specific flags are used.

Dependencies: IPv6 routing header parsing, `ipv6_optlen`, xtables RT ABI.

Integration role: routing-header-aware filter for legacy ip6tables.

Risks: logic is tailored to classic routing headers and RT0-era semantics; packet truncation sets `hotdrop`; strict address-list matching can be fragile and less relevant on modern networks where RH0 is obsolete.

Study notes: the RT0-specific validation in `rt_mt6_check` is the key clue about intended usage.
