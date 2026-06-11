# Research: sources/bpf-next/net/dsa/tag_ocelot.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_ocelot.c`
Purpose: tagger for NXP Ocelot/Seville switches using an NPI injection/extraction header pair, not VLAN-based tagging.

Important symbols/configuration: `ocelot_xmit_common()` prepends a short prefix plus full injection header, filling source, QoS class, VLAN TCI/tag type, optional PTP rewrite op, and later destination mask (`ocelot_ifh_set_dest` or `seville_ifh_set_dest`). `ocelot_rcv()` reverses conduit RX mangling, parses extraction metadata, restores skb layout/checksum, sets source user port, and optionally rewrites visible VLAN state from extraction metadata when VLAN filtering is enabled.

Dependencies/integration: closely tied to `<linux/dsa/ocelot.h>` helpers/macros and Ocelot SKB CB state (`OCELOT_SKB_CB`). `promisc_on_conduit = true` indicates conduit filter requirements.

Risks: RX path performs multiple manual head/data pointer adjustments and checksum bookkeeping; VLAN rewrite behavior depends on whether classified VLAN should override packet header state; some reflected frames from bare conduit are intentionally dropped without logs.

Study notes: this is the non-8021q Ocelot path. Compare against `tag_ocelot_8021q.c` for the alternate VLAN-based design.
