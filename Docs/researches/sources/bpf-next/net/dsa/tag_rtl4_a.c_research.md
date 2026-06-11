# Research: sources/bpf-next/net/dsa/tag_rtl4_a.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_rtl4_a.c`
Purpose: Realtek proprietary 4-byte protocol-A tagger for RTL8366RB-style devices.

Important symbols/configuration: header is `ETH_P_REALTEK` plus a 16-bit protocol/port word; TX pads to minimum Ethernet length, inserts protocol `0xa`, and writes destination mask/port bits. RX treats non-Realtek ethertype as pass-through, validates protocol nibble, extracts port, strips header, and sets offload mark.

Dependencies/integration: standard DSA etype-header helpers and `dsa_conduit_find_user()`.

Risks: protocol interpretation is partly reverse-engineered per file comment; RX permissively passes through non-Realtek ethertypes rather than dropping, which matters if the conduit sees mixed traffic.

Study notes: contrast with `tag_rtl8_4.c`; same ethertype family, incompatible format.
