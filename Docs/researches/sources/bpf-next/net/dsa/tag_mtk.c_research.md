# Research: sources/bpf-next/net/dsa/tag_mtk.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_mtk.c`
Purpose: Mediatek DSA tagger using a 4-byte special tag that can be combined with an existing 802.1Q/802.1ad header.

Important symbols/configuration: `mtk_tag_xmit()` distinguishes untagged, `0x8100`, and `0x88a8` VLAN protocols and only allocates extra headroom for untagged frames; byte 0 encodes whether the special tag is combined with a VLAN TPID, byte 1 carries destination port mask. RX removes the special tag, strips the inserted ethertype header, and extracts source port from low 3 bits.

Dependencies/integration: uses DSA etype-header helpers and `dsa_conduit_find_user()`. Queue mapping is set to the destination port index on TX.

Risks: TX behavior depends on preexisting skb protocol and assumes the switch expects combined parsing of VLAN+special tag; receive path ignores any richer metadata beyond port number.

Study notes: notable for not always growing headroom, depending on whether an outer VLAN header already exists.
