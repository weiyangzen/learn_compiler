# Research: sources/bpf-next/net/bridge/netfilter/ebt_ip.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_ip.c`
Purpose: legacy ebtables IPv4 match covering TOS, source/destination CIDR-like masked addresses, L4 protocol, ports, ICMP ranges, and IGMP types.

Important symbols/configuration: `ebt_ip_mt()` parses `iphdr`, optionally parses transport/ICMP/IGMP headers when `EBT_IP_PROTO` is set, and rejects non-first fragments for L4 field checks; `ebt_ip_mt_check()` enforces valid protocol/mask combinations and range ordering.

Dependencies and integration: xtables bridge match `"ip"`; depends on UAPI `ebt_ip.h` and `skb_header_pointer()` for safe reads.

Risks: L4 fields are only meaningful when protocol constraints are set correctly; fragment handling intentionally refuses offset fragments, which userspace rules must understand.

Study notes: the check function is nearly as important as the matcher because it encodes which bitmask/protocol combinations are legal.
