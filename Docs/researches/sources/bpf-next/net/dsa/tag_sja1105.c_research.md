# Research: sources/bpf-next/net/dsa/tag_sja1105.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_sja1105.c`
Purpose: combined tagger for NXP SJA1105 and SJA1110 families, mixing shared `tag_8021q` VLAN tagging with special handling for management traffic, meta/timestamp follow-up frames, and SJA1110 in-band control extensions.

Important symbols/configuration: `struct sja1105_tagger_private` holds exported `sja1105_tagger_data`, a meta-frame pairing state machine (`stampable_skb` under `meta_lock`), and an xmit worker. `sja1105_xmit()`/`sja1110_xmit()` use VLAN-based `dsa_8021q_xmit()` for normal traffic but special-case link-local management packets; SJA1110 may prepend `ETH_P_SJA1110` headers and append trailers containing timestamps/port/switch info. RX paths decode either synthetic VLAN tags, meta follow-up frames, or SJA1110 in-band control headers, then resolve users via `dsa_tag_8021q_find_user()`.

Dependencies/integration: heavily depends on `<linux/dsa/sja1105.h>`, `<linux/dsa/8021q.h>`, packing helpers, per-switch deferred TX and meta timestamp callbacks, and DSA bridge/VLAN state. `flow_dissect` hooks adjust protocol offset expectations for the stack.

Risks: most complex state machine in this subset. Meta-frame pairing relies on strict hardware ordering and a single buffered `stampable_skb`; unexpected meta/link-local sequences log and drop. Management traffic path differs materially from data traffic, and SJA1110 adds yet another parallel extension format with header/trailer trimming and `host_only` semantics.

Study notes: treat this as three layers: shared VLAN tagging, link-local management special path, and SJA1110 control-extension path. Reading top-down is essential.
