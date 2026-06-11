# Research: sources/bpf-next/net/bridge/netfilter/ebt_arpreply.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_arpreply.c`
Purpose: ebtables target that synthesizes an ARP reply in response to ARP requests, then returns a configured ebtables verdict.

Important symbols/configuration: `ebt_arpreply_tg()` validates that the packet is an Ethernet/IPv4 ARP request, extracts sender/target addresses, and calls `arp_send()` with the configured reply MAC; `ebt_arpreply_tg_check()` restricts use to ARP frames and rejects invalid base-chain `RETURN`.

Dependencies and integration: registered as xtables target `"arpreply"` on the `"nat"` table and `NF_BR_PRE_ROUTING`/bridge hook set; depends on bridge ebtables control flow via returned verdict.

Risks: target actively emits packets, so misuse changes network behavior rather than only filtering; assumes classical Ethernet/IPv4 ARP shape and silently continues for other ARP forms.

Study notes: unlike pure NAT targets here, this one generates a new ARP response instead of rewriting the existing frame.
