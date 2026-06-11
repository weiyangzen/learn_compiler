# Research: sources/bpf-next/net/bridge/netfilter/ebt_snat.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_snat.c`
Purpose: ebtables target for source MAC translation, with optional ARP payload source-MAC rewriting.

Important symbols/configuration: `ebt_snat_tg()` rewrites Ethernet source MAC, optionally patches the sender hardware address inside ARP unless `NAT_ARP_BIT` suppresses that behavior, and returns the encoded verdict; `ebt_snat_tg_check()` validates verdict bits and `NAT_ARP_BIT` usage.

Dependencies and integration: xtables target `"snat"` restricted to `"nat"` postrouting.

Risks: ARP payload mutation is protocol-specific and easy to overlook; combined verdict/flag encoding again makes validation important; does not recompute `pkt_type`, unlike DNAT/redirect.

Study notes: compare with `ebt_dnat.c` to see the asymmetry: source rewrite needs ARP payload consideration, destination rewrite needs `pkt_type` adjustment.
