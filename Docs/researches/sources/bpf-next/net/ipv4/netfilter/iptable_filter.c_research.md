# Research: sources/bpf-next/net/ipv4/netfilter/iptable_filter.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/iptable_filter.c`
- Purpose: concrete legacy IPv4 `filter` table module.
- Important symbols: `packet_filter` defines valid hooks (`LOCAL_IN`, `FORWARD`, `LOCAL_OUT`); module parameter `forward` changes the default FORWARD policy in the bootstrap ruleset; `iptable_filter_table_init()` patches that initial rule before registration.
- Dependencies: `ip_tables.c` exports, xtables template/hook-op helpers, per-net table lifecycle.
- Integration role: supplies the standard iptables filter table instance.
- Risks: `forward` is module-load-time behavior affecting default policy and per-net initialization path; if `forward` remains true, `iptable_filter_net_init()` skips extra table init because the xtables template path handles normal creation.
- Study notes: small wrapper around the generic iptables engine with one policy customization.
