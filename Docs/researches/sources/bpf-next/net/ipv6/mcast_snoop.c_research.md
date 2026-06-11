# Research: sources/bpf-next/net/ipv6/mcast_snoop.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/mcast_snoop.c`
Purpose: validates whether an skb is a sane IPv6 MLD packet for snooping consumers.

Important symbols/configuration: `ipv6_mc_check_mld` is the exported entry point. It stages validation through `ipv6_mc_check_ip6hdr`, `ipv6_mc_check_exthdrs`, `ipv6_mc_check_icmpv6`, and `ipv6_mc_check_mld_msg`; specialized checks cover `ipv6_mc_check_mld_reportv2` and `ipv6_mc_check_mld_query`.

Dependencies: IPv6 header parsing helpers (`ipv6_skip_exthdr`, `ipv6_transport_len`), MLD structs, checksum validation (`skb_checksum_validate`, `ip6_compute_pseudo`), and `ipv6_mc_may_pull`.

Integration role: shared front-end sanity filter for bridge or switch-style MLD snooping logic; it normalizes transport-header position and screens malformed packets before higher-level snoopers inspect message contents.

Risks: it is intentionally strict on hop-by-hop/ICMPv6 structure and link-local requirements, so any caller assuming “best effort parse” will get drops instead; checksum path may clone/trim skb (`skb_checksum_trimmed`) and callers must honor the contract about freeing returned skb if different.

Study notes: the file is small and linear; main value is understanding exact packet-shape assumptions for MLD snooping versus the fuller host-side MLD logic in `mcast.c`.
