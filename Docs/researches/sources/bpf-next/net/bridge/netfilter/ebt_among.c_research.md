# Research: sources/bpf-next/net/bridge/netfilter/ebt_among.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_among.c`
Purpose: legacy ebtables match for membership in source/destination MAC/IP sets encoded as “wormhash” tables.

Important symbols/configuration: `ebt_mac_wormhash_contains()` performs bucketed lookup keyed by last MAC byte; `get_ip_src()` / `get_ip_dst()` extract IPv4 or ARP addresses; `ebt_among_mt_check()` validates offsets, packed blob sizes, pool sizes, and wormhash integrity.

Dependencies and integration: uses custom packed data structures from `linux/netfilter_bridge/ebt_among.h`; registers xtables match `"among"` with variable `matchsize = -1`, which is why the ebtables compat path has a special case.

Risks: this is an ABI-sensitive variable-sized blob parser; offset/size validation is security-critical because userspace embeds internal tables inside the match payload; matching depends on skb header-pointer reads from raw IP/ARP layouts.

Study notes: this file is a good example of why `ebtables.c` has unusually complex 32-bit compatibility and variable-size translation logic.
