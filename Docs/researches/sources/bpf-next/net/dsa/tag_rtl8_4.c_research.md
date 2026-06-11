# Research: sources/bpf-next/net/dsa/tag_rtl8_4.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_rtl8_4.c`
Purpose: Realtek 8-byte protocol-4 tagger supporting both head-inserted (`rtl8_4`) and trailer (`rtl8_4t`) layouts for RTL8365MB-style devices.

Important symbols/configuration: `rtl8_4_write_tag()` centralizes tag construction with Realtek ethertype, protocol `0x04`, `KEEP`, `LEARN_DIS`, and forwarding mask; `rtl8_4_read_tag()` validates ethertype/protocol, interprets reason code (`FORWARD` vs `TRAP`), resolves source port, and conditionally sets offload mark. Separate TX/RX paths differ only in tag placement and checksum handling.

Dependencies/integration: uses both headroom and tailroom DSA patterns, plus checksum completion for trailing-tag TX when `CHECKSUM_PARTIAL`.

Risks: TX/RX bitfields are asymmetric (`RX` is forwarding mask on TX, `TX` is ingress port on RX); trailer version requires linearization/trim and is sensitive to checksum/offload correctness.

Study notes: a clear example of protocol reuse across two physical placements.
