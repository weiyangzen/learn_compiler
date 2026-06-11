# Research: sources/bpf-next/include/linux/ieee80211-mesh.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/ieee80211-mesh.h`
- Purpose: 802.11 mesh networking definitions for mesh headers, configuration/path-selection elements, channel switch, RANN, and action codes.
- Important symbols/config: `struct ieee80211s_hdr`, `ieee80211_mesh_chansw_params_ie`, `ieee80211_meshconf_ie`, `ieee80211_rann_ie`; enums for PREQ flags, mesh capabilities, action codes, sync/path/metric identifiers, and root modes.
- Dependencies: only basic types and Ethernet sizes; layouts are protocol-facing packed structs.
- Integration role: used by mesh-capable wireless stack code to parse/build mesh management/action frames and reason about protocol identifiers/capability bits.
- Risks: mostly raw wire definitions with no helpers; consumers must perform their own length/endian validation. Mesh header address-extension flags (`MESH_FLAGS_AE*`) affect frame layout interpretation.
- Study notes: the file captures control-plane identifiers rather than algorithms; pairing it with HWMP/path-selection implementation is necessary to see how PREQ/PREP/RANN fields are consumed.
