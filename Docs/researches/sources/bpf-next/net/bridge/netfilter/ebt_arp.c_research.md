# Research: sources/bpf-next/net/bridge/netfilter/ebt_arp.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_arp.c`
Purpose: legacy ebtables match for ARP/RARP fields including opcode, hardware/protocol types, IPv4 sender/target addresses, gratuitous ARP, and sender/target MAC addresses.

Important symbols/configuration: `ebt_arp_mt()` progressively validates and extracts `struct arphdr`, protocol-length assumptions, then IP/MAC payload fields; `ebt_arp_mt_check()` requires `ETH_P_ARP` or `ETH_P_RARP` and checks bitmask/inversion validity.

Dependencies and integration: xtables bridge match `"arp"`; depends on UAPI `ebt_arp.h` field definitions and generic `skb_header_pointer()` safe parsing.

Risks: payload parsing assumes ARP payload layout consistency with header lengths; incorrect ethproto matching is rejected in `checkentry`, so rule installation correctness matters.

Study notes: the code is conservative: it bails on any short header or length mismatch before field comparison.
