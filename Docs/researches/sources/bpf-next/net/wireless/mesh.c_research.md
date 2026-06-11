# Research: sources/bpf-next/net/wireless/mesh.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/mesh.c`
- Purpose: cfg80211 mesh defaults plus join/leave/channel configuration logic.
- Important symbols: exported defaults `default_mesh_config` and `default_mesh_setup`; operational helpers `__cfg80211_join_mesh()`, `cfg80211_set_mesh_channel()`, and `cfg80211_leave_mesh()`.
- Dependencies: driver ops `join_mesh`/`leave_mesh` or special-case `libertas_set_mesh_channel`, channel/regulatory validation from `chan.c`, QoS map reset, DFS scheduling.
- Integration role: normalizes mesh setup, chooses fallback channels/basic rates, enforces security/DFS/regulatory constraints, and stores active mesh ID/chandef/beacon interval in `wireless_dev`.
- Risks: behavior diverges for libertas-only workaround path. Channel fallback picks the first non-`NO_IR`/non-disabled/non-radar channel, which is simple but policy-light.
- Study notes: mesh uses cfg80211 regulatory “can beacon” checks before driver join; defaults embedded here are part of the externally visible mesh behavior if userspace omits fields.
