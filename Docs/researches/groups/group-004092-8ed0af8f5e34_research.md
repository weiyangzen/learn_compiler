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

## `sources/bpf-next/net/mac80211/mesh_hwmp.c`
Purpose: Hybrid Wireless Mesh Protocol implementation. It builds/parses PREQ/PREP/PERR/RANN management IEs, maintains route freshness/metrics, drives discovery retries, and chooses forwarding behavior for path selection frames.

- Important symbols:
  - IE accessor macros (`PREQ_IE_*`, `PREP_IE_*`, `PERR_IE_*`) decode packed management elements, with `AE_F_SET()` handling address-extension layouts.
  - `mesh_path_sel_frame_tx()` is the common encoder/transmitter for PREQ/PREP/RANN.
  - `mesh_path_error_tx()` builds deferred PERR frames and rate-limits them with `ifmsh->next_perr`.
  - `ieee80211s_update_metric()` and `airtime_link_metric_get()` maintain EWMA loss/rate estimates and derive the airtime metric; `LINK_FAIL_THRESH` can trigger `mesh_plink_broken()`.
  - `hwmp_route_info_get()` is the main route-learning path: it validates sequence numbers, updates originator/transmitter `mesh_path`s, changes next hop, flushes fast-tx cache on path changes, and releases queued frames.
  - `mesh_queue_preq()`, `mesh_path_start_discovery()`, `mesh_path_timer()` implement queued/discrete discovery with retry/backoff and fallback-to-gate behavior.
- Dependencies/configuration:
  - Depends heavily on `mesh.h` contracts plus peer state from `sta_info`.
  - Uses mesh config fields in `sdata->u.mesh.mshcfg` for traversal times, retry counts, TTLs, confirmation intervals, refresh thresholds.
  - Assumes parsed management elements come from `ieee802_11_parse_elems()`.
- Integration role:
  - RX entrypoint is `mesh_rx_path_sel_frame()`, which validates peer link establishment before processing HWMP action frames.
  - TX path integration happens via `mesh_nexthop_lookup()` / `mesh_nexthop_resolve()`: if no active path exists, traffic is queued on `mpath->frame_queue` and discovery starts.
  - Interacts with the path table for creation/update/deletion and with fast-xmit cache invalidation on route changes.
- Risks:
  - Frame parser currently accepts only fixed PREQ/PREP/PERR lengths (`37`, `31`, `15`), explicitly excluding multi-destination or AE variants.
  - Sequence-number freshness logic is subtle: reboot/bounce handling uses `MAX_SANE_SN_DELTA`, and stale logic errors would blackhole or flap routes.
  - Discovery is timer and queue driven; races around `MESH_PATH_REQ_QUEUED`/`RESOLVING` are correctness-critical.
  - Macros `disc_timeout_jiff(s)` and `root_path_confirmation_jiffies(s)` reference `sdata` internally rather than the macro argument; usage is consistent here but brittle.
- Study notes:
  - Read `hwmp_route_info_get()` first; it explains how routing state is learned.
  - Then follow the unresolved-data flow: `mesh_nexthop_resolve()` -> `mesh_queue_preq()` -> `mesh_path_start_discovery()` -> `mesh_path_timer()`.

## `sources/bpf-next/net/mac80211/mesh_pathtbl.c`
Purpose: mesh path table and fast-tx cache implementation. It owns allocation, hash-table/list indexing, expiry, gate bookkeeping, frame queue transfer, and cleanup for both direct mesh paths and MPP proxy paths.

- Important symbols:
  - `mesh_rht_params` and `fast_tx_rht_params` define rhashtable layouts for `struct mesh_path` and `struct ieee80211_mesh_fast_tx`.
  - `mesh_path_assign_nexthop()` updates the RCU next-hop pointer and rewrites queued frame headers in-place.
  - `prepare_for_gate()` and `mesh_path_move_to_queue()` retarget queued traffic through a gate, adding mesh address-extension fields when needed.
  - `mesh_path_add()`, `mpp_path_add()`, `mesh_path_del()`, `mesh_path_flush_by_nexthop()`, `mesh_path_flush_by_iface()` are the main lifecycle entrypoints.
  - Fast-xmit maintenance lives in `mesh_fast_tx_get()`, `mesh_fast_tx_cache()`, `mesh_fast_tx_gc()`, and flush helpers.
  - `mesh_plink_broken()` deactivates all routes using a failed peer and emits PERRs.
- Dependencies/configuration:
  - Uses Linux `rhashtable`, RCU lists, SKB queues, timers, and internal mac80211 fast-xmit/key abstractions.
  - Respects limits from `mesh.h`, especially queue sizes and max path count.
- Integration role:
  - Supplies shared storage and lookup primitives for HWMP and peer-link code.
  - Connects routing and forwarding: path activation immediately releases buffered frames via `mesh_path_tx_pending()`.
  - Gate support provides last-resort forwarding when direct discovery exhausts retries.
- Risks:
  - `mesh_path_fix_nexthop()` claims caller must hold `state_lock`, but it acquires that lock itself; that mismatch could cause confusion or deadlocks if used per comment.
  - `mesh_path_add()` increments `mpaths` before allocation/insert; error handling depends on later `mesh_path_free_rcu()` decrements during deletion, so this counter path is worth validating carefully in failures.
  - `prepare_for_gate()` expands SKBs with `skb_push()` and `memmove()`; callers must guarantee headroom.
  - `mesh_fast_tx_cache()` only supports selected ciphers and hardware-uploaded, untainted keys; fast path silently declines otherwise.
- Study notes:
  - The walk-list plus rhashtable dual indexing is central: hash for lookup, hlist for iteration/GC.
  - Gate logic is easier to understand by tracing `mesh_path_timer()` in `mesh_hwmp.c` into `mesh_path_send_to_gates()` here.

## `sources/bpf-next/net/mac80211/mesh_plink.c`
Purpose: mesh peer-link management (MPM) state machine. It processes self-protected mesh peering frames, allocates neighbor STA entries, negotiates capability/rate state, manages timers/retries, and updates MBSS protection settings when peers establish or drop.

- Important symbols:
  - `enum plink_event` plus `mplstates[]` / `mplevents[]` define the FSM vocabulary.
  - `mesh_plink_frame_tx()` constructs OPEN/CONFIRM/CLOSE action frames and appends mesh/security/capability IEs, including HT/VHT/HE/EHT.
  - `mesh_plink_timer()` handles retry, confirm timeout, and holding timeout transitions.
  - `mesh_plink_open()`, `mesh_plink_deactivate()`, `mesh_plink_block()`, `mesh_plink_fsm()` are the operational control points.
  - `mesh_sta_info_get()` / `mesh_neighbour_update()` tie beacon/action parsing to STA creation and initial capability learning.
  - `mesh_set_short_slot_time()` and `mesh_set_ht_prot_mode()` recompute BSS-wide PHY protection mode from established peers.
- Dependencies/configuration:
  - Relies on mesh config (`auto_open_plinks`, retry/confirm/holding timers, power mode, RSSI threshold, security mode).
  - Uses station capability parsing helpers for HT/VHT/HE/EHT and rate-control update hooks.
  - Suppresses kernel-side peering if `user_mpm` or authenticated mesh security delegates management to userspace.
- Integration role:
  - `mesh_rx_plink_frame()` is the RX entrypoint for peer management actions.
  - Established peers feed routing/power-save subsystems; deactivation flushes routes via `mesh_path_flush_by_nexthop()`.
  - `mesh_neighbour_update()` also releases buffered PS traffic based on peer beacons/probe responses.
- Risks:
  - FSM correctness depends on matching LLID/PLID and exact IE lengths; malformed or reordered exchanges are dropped or closed.
  - Timer logic explicitly handles races with concurrent state changes; this area is fragile under concurrency.
  - Userspace-managed peering and secure-mesh paths intentionally avoid kernel STA auto-allocation, so behavior changes significantly with config.
  - AIDs are allocated by scanning all local STAs; exhaustion or stale AID visibility would impact PS/TIM behavior.
- Study notes:
  - Read `mesh_plink_get_event()` and `mesh_plink_fsm()` together; they encode most protocol behavior.
  - Track where BSS change flags are returned; peer establishment affects beaconing, HT protection, slot timing, and power-save state.

## `sources/bpf-next/net/mac80211/mesh_ps.c`
Purpose: mesh power-save support. It tracks local and peer mesh PM modes, sets frame-level PM/PSL bits, manages mesh peer service periods (MPSP), and releases buffered traffic accordingly.

- Important symbols:
  - `mps_qos_null_get()` / `mps_qos_null_tx()` create and send QoS Null triggers/announcements.
  - `ieee80211_mps_local_status_update()` computes the interface-wide non-peer PM mode based on peering activity and per-peer sleep modes.
  - `ieee80211_mps_set_sta_local_pm()` changes local PM toward one peer and may send an announcement frame.
  - `ieee80211_mps_set_frame_flags()` writes the PM bit and mesh PS level into outgoing headers.
  - `ieee80211_mps_sta_status_update()` maps peer/non-peer PM into buffering flags like `WLAN_STA_PS_STA`, `WLAN_STA_MPSP_OWNER`, `WLAN_STA_MPSP_RECIPIENT`.
  - MPSP flow is driven by `ieee80211_mpsp_trigger_process()`, `mpsp_trigger_send()`, `mps_frame_deliver()`, and `ieee80211_mps_frame_release()`.
- Dependencies/configuration:
  - Consumes mesh peer state (`plink_state`, `local_pm`, `peer_pm`, `nonpeer_pm`) and standard PS buffers (`ps_tx_buf`, `tx_filtered`).
  - Uses TIM/awake-window elements from parsed beacons/probe responses.
- Integration role:
  - Called from TX preparation (`ieee80211_mps_set_frame_flags()`), RX path (`ieee80211_mps_rx_h_sta_process()`), peer-link changes, and buffered-frame release on neighbor updates.
  - Couples power-save behavior to beacon update decisions through `BSS_CHANGED_BEACON`.
- Risks:
  - `ieee80211_mps_local_status_update()` uses boolean-negation comparisons like `!ifmsh->ps_peers_light_sleep != !light_sleep_cnt`; correct but easy to misread.
  - MPSP ownership/recipient flag handling is stateful and distributed between TX-status and RX processing; missing an ACK/status path could strand buffered frames.
  - `mps_frame_deliver()` rewrites `MoreData`/`EOSP` bits across collected SKBs; ordering assumptions matter.
- Study notes:
  - Focus on the two layers of PM state: per-peer (`local_pm`/`peer_pm`) vs interface-wide non-peer PM.
  - The QoS Null helpers are the key protocol mechanism for both PM advertisement and MPSP triggering.

## `sources/bpf-next/net/mac80211/mesh_sync.c`
Purpose: mesh timing synchronization support, currently implementing neighbor-offset synchronization. It measures TSF offset from received beacons, tracks clock drift, and schedules TSF correction work.

- Important symbols:
  - Constants `TOFFSET_MINIMUM_ADJUSTMENT`, `TOFFSET_SET_MARGIN`, `TOFFSET_MAXIMUM_ADJUSTMENT` define local policy thresholds, explicitly noted as non-standard.
  - `struct sync_method` pairs a sync method ID with `ieee80211_mesh_sync_ops`.
  - `mesh_sync_adjust_tsf()` applies the accumulated negative correction either via driver offset support or explicit TSF get/set.
  - `mesh_sync_offset_rx_bcn_presp()` derives `t_offset`, updates per-peer setpoints, rejects peers adjusting TBTT, and accumulates maximum clock drift.
  - `mesh_sync_offset_adjust_tsf()` turns accumulated drift into deferred mesh work via `MESH_WORK_DRIFT_ADJUST`.
  - `ieee80211_mesh_sync_ops_get()` exposes the method table.
- Dependencies/configuration:
  - Depends on driver TSF hooks (`drv_offset_tsf`, `drv_get_tsf`, `drv_set_tsf`) and RX timestamp support.
  - Uses `ifmsh->mesh_sp_id` to verify the active synchronization mode.
- Integration role:
  - Provides pluggable sync ops consumed elsewhere in mesh beacon/probe processing and mesh workqueue handling.
  - Bridges RX measurements to deferred TSF adjustment work instead of adjusting directly in receive context.
- Risks:
  - Only neighbor-offset sync is present; unsupported methods return `NULL`.
  - TSF correction uses local heuristics and driver capability fallbacks; low-quality timestamps or absent TSF support reduce precision.
  - Large offset jumps reset the setpoint, treating them as peer restarts or instability.
- Study notes:
  - This file is small but tightly coupled to beacon RX and workqueue scheduling elsewhere.
  - The distinction between `t_offset`, `t_offset_setpoint`, and accumulated `sync_offset_clockdrift_max` is the main concept to internalize.
