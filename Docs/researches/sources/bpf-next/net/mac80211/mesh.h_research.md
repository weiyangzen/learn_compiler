# Research: sources/bpf-next/net/mac80211/mesh.h

Source group: `group-004092-8ed0af8f5e34`
Grouped report: `Docs/researches/groups/group-004092-8ed0af8f5e34_research.md`

## `sources/bpf-next/net/mac80211/mesh.h`
Purpose: central mesh interface contract for mac80211. It defines mesh path state, fast-tx cache structures, recent multicast cache, timing/size limits, and the function surface shared by routing, peering, power-save, and sync code.

- Important symbols:
  - `enum mesh_path_flags` encodes path lifecycle and control-state: active, resolving, fixed, resolved, queued, deleted, sequence-valid.
  - `struct mesh_path` is the core routing object: destination/MPP MACs, RCU next-hop pointer, timer, queued unresolved frames, sequence/metric/hop/expiry data, gate/root flags, `path_change_count`, and fast-tx refresh bookkeeping.
  - Fast transmit cache types are split by forwarding mode via `enum ieee80211_mesh_fast_tx_type`; `struct ieee80211_mesh_fast_tx` caches prebuilt headers plus owning `mpath`/`mppath`.
  - `struct mesh_rmc` / `struct rmc_entry` implement duplicate multicast suppression.
  - Hard limits and timing knobs include `MESH_MAX_PLINKS`, `MESH_MAX_MPATHS`, `MESH_FRAME_QUEUE_LEN`, `MESH_PATH_EXPIRE`, and fast-tx cache thresholds.
- Dependencies/configuration:
  - Pulls in kernel types, Jenkins hash support, and internal mac80211 state from `ieee80211_i.h`.
  - `#ifdef CONFIG_MAC80211_MESH` gates real mesh helpers vs no-op stubs.
  - Many declarations depend on cfg80211/mac80211 types such as `sta_info`, `ieee80211_sub_if_data`, `ieee80211_mgmt`, `sk_buff`.
- Integration role:
  - Serves as the ABI-like internal header for `mesh_hwmp.c`, `mesh_pathtbl.c`, `mesh_plink.c`, `mesh_ps.c`, and `mesh_sync.c`.
  - Inline helpers couple peer-link counts to beacon/BSS-change notifications and define the shared “activate path” semantics.
- Risks:
  - `mesh_path.flags` is an enum-typed bitmask; callers must treat it as flags consistently.
  - `mesh_path_fix_nexthop()` is documented as requiring `state_lock`, but its definition later also locks internally, which is worth checking for lock-contract drift.
  - Path objects mix timer, queue, RCU, and spinlock lifetimes; misuse can easily create stale next-hop access.
- Study notes:
  - Start here to map subsystem boundaries.
  - Track where `MESH_PATH_RESOLVING`, `MESH_PATH_RESOLVED`, and `MESH_PATH_REQ_QUEUED` transition; those three drive most routing behavior.
