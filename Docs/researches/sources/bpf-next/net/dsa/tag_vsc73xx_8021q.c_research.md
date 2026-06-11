# Research: sources/bpf-next/net/dsa/tag_vsc73xx_8021q.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_vsc73xx_8021q.c`
Purpose: VLAN-based tagger for VSC73XX switches built on the shared `tag_8021q` helper API.

Important symbols/configuration: TX uses `dsa_tag_8021q_standalone_vid()` for ordinary traffic and switches to bridge VID for offloaded forwarding under VLAN-unaware bridges; if bridge VLAN filtering is enabled, it leaves the skb unchanged and relies on hardware VLAN forwarding. RX delegates decoding to `dsa_8021q_rcv()` and user lookup to `dsa_tag_8021q_find_user()`.

Dependencies/integration: thin wrapper around `tag_8021q` helpers; registered as `DSA_TAG_PROTO_VSC73XX_8021Q`.

Risks: forwarding behavior depends on `skb->offload_fwd_mark` and bridge VLAN mode, so packet treatment differs between standalone, VLAN-aware bridge, and VLAN-unaware bridge cases.

Study notes: this is the simplest consumer of the shared 802.1Q tagging framework.
