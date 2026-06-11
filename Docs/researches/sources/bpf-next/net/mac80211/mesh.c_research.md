# Research: sources/bpf-next/net/mac80211/mesh.c

Source group: `group-004091-9f515c90574b`
Grouped report: `Docs/researches/groups/group-004091-9f515c90574b_research.md`

## `sources/bpf-next/net/mac80211/mesh.c`
- Purpose: mesh-mode control plane and beaconing. It handles mesh interface init/teardown, beacon/IE construction, peer/config matching, housekeeping timers, path/root work scheduling, multicast replay cache (RMC), fast TX for mesh forwarding, and queued management frame processing including mesh CSA.
- Important symbols: `mesh_matches_local()` validates peer mesh config and channel compatibility; `mesh_rmc_check()` implements duplicate suppression for multicast mesh frames; the `mesh_add_*_ie()` family builds mesh beacons/probe responses; `ieee80211_mesh_build_beacon()` / `_rebuild_beacon()` assemble and RCU-swap beacon data; `ieee80211_start_mesh()` / `ieee80211_stop_mesh()` control mesh-mode lifetime; `ieee80211_mesh_rx_queued_mgmt()` and `ieee80211_mesh_work()` are the main RX/work dispatchers.
- Dependencies/integration: uses driver ops, queue/WMM helpers, key teardown (`ieee80211_free_keys()`), link-info notifications, path-table/peer-link helpers, and the generic per-interface worker from `iface.c`.
- Configuration/state: `ifmsh->wrkq_flags` and `mbss_changed` are the core deferred-work bitsets. Beacon contents depend on current channel definition, supported band capabilities, security, CSA state, and mesh config fields. CSA state is stored in `ifmsh->csa` plus TTL/pre-value role tracking.
- Risks: many paths depend on correct beacon rebuild and RCU replacement. CSA handling is easy to break because it combines mesh-specific TTL/pre-value logic with generic channel-switch parsing and DFS policy. `mesh_allocated`/`rm_cache` are global, so lifetime spans all mesh interfaces.
- Study notes: the mesh worker is a hub: housekeeping, root announcements, TSF drift adjustment, and beacon/BSS updates all converge there. For behavior tracing, pair `ieee80211_start_mesh()` with `ieee80211_mesh_build_beacon()` and `ieee80211_mesh_rx_queued_mgmt()`.
