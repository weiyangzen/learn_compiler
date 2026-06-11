# Research: sources/bpf-next/net/dsa/tag.h

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/tag.h`
- Purpose: inline helpers and registration macros for DSA tagging protocols.
- Important symbols: `dsa_tag_protocol_overhead`, `dsa_conduit_find_user`, `dsa_software_vlan_untag`, `dsa_xmit_port_mask`, `dsa_strip_etype_header`, `dsa_alloc_etype_header`, tag-driver module registration macros.
- Dependencies/integration: shared by DSA core and individual tagger implementations; reaches into bridge VLAN helpers, HSR, and user-port state.
- Behavior: provides common RX/TX header manipulation, user-port lookup, software VLAN untagging policies, HSR-aware transmit port masks, and modalias-based auto-load helpers.
- Risks/study notes: the file documents a known FIXME in VLAN-unaware bridge untagging, where the private VID is incorrectly assumed to equal the bridge PVID; that is an explicit correctness caveat worth tracking when studying tagger/bridge interactions.
