# Research: sources/bpf-next/net/dsa/tag_lan9303.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_lan9303.c`
Purpose: DSA tagger for LAN9303, which uses a standard 802.1Q tag format but assigns special semantics to the VID bits.

Important symbols/configuration: TX chooses between ALR lookup (`LAN9303_TAG_TX_USE_ALR`) and direct-port/STP-override mode via `lan9303_xmit_use_arl()`, based on whether the chip is bridged and destination is unicast. RX extracts source port from the decoded VLAN TCI and treats IGMP/STP trap bits as “not forwarded by hardware”.

Dependencies/integration: depends on `struct lan9303` in switch private data for `is_bridged`, DSA etype-header helpers, and generic VLAN extraction paths (`skb_vlan_tag_present()` vs parsing header).

Risks: behavior depends on bridge state held in the switch private struct; hardware-specific overloading of VID bits means coexistence with normal VLAN handling is delicate; receive path trusts low 2 bits as source port.

Study notes: conceptually adjacent to `tag_8021q.c`, but this file implements a chip-specific, non-shared VLAN-tag interpretation.
