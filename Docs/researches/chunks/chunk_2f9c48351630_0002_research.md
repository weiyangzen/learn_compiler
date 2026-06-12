# Chunk Research: chunk_2f9c48351630_0002

Source path: `sources/linux/include/net/mac80211.h`  
Line range: 6414-8135

## Scope

This chunk is the final public driver-facing section of `include/net/mac80211.h`. It consists mostly of exported mac80211 helper prototypes, iterator macros, and small `static inline` wrappers used by wireless drivers and rate-control modules. It starts in the documentation tail for interface iteration and includes the header's closing `#endif`.

The visible surface covers interface/station/key/channel-context iteration, workqueue helpers, TX/RX Block Ack aggregation control, station lookup and power-save notifications, airtime accounting and TXQ scheduling, rate-control registration, channel-width/type/capability helpers, managed/AP connection notifications, P2P NoA parsing state, TDLS/TID reservation, NAN event notifications, MLO active-link and RX OMI bandwidth helpers, channel-context emulation helpers, and transmit encryption/preparation helpers.

## APIs And Types

- Interface and station iteration: `ieee80211_iterate_active_interfaces()`, `ieee80211_iterate_active_interfaces_atomic()`, `__ieee80211_iterate_interfaces()`, `for_each_interface`, `for_each_active_interface`, `ieee80211_iterate_active_interfaces_mtx()`, `ieee80211_iterate_stations_atomic()`, `__ieee80211_iterate_stations()`, `for_each_station`, and `ieee80211_iterate_stations_mtx()`.
- mac80211 workqueue helpers: `ieee80211_queue_work()` and `ieee80211_queue_delayed_work()`.
- TX aggregation and station lookup/control: `ieee80211_refresh_tx_agg_session_timer()`, `ieee80211_start_tx_ba_session()`, `ieee80211_start_tx_ba_cb_irqsafe()`, `ieee80211_stop_tx_ba_session()`, `ieee80211_stop_tx_ba_cb_irqsafe()`, `ieee80211_find_sta()`, `ieee80211_find_sta_by_ifaddr()`, `ieee80211_find_sta_by_link_addrs()`, `ieee80211_sta_block_awake()`, `ieee80211_sta_eosp()`, `ieee80211_send_eosp_nullfunc()`, `ieee80211_sta_recalc_aggregates()`, `ieee80211_sta_register_airtime()`, and `ieee80211_txq_airtime_check()`.
- Key and channel-context iteration: `ieee80211_iter_keys()`, `ieee80211_iter_keys_rcu()`, `ieee80211_iter_chan_contexts_atomic()`, and `ieee80211_iter_chan_contexts_mtx()`.
- Connection, channel switch, CQM, DFS, and remain-on-channel notifications: `ieee80211_ap_probereq_get()`, `ieee80211_beacon_loss()`, `ieee80211_connection_loss()`, `ieee80211_disconnect()`, `ieee80211_resume_disconnect()`, `ieee80211_hw_restart_disconnect()`, `ieee80211_cqm_rssi_notify()`, `ieee80211_cqm_beacon_loss_notify()`, `ieee80211_radar_detected()`, `ieee80211_chswitch_done()`, `ieee80211_channel_switch_disconnect()`, `ieee80211_request_smps()`, `ieee80211_ready_on_channel()`, and `ieee80211_remain_on_channel_expired()`.
- RX aggregation support: `ieee80211_stop_rx_ba_session()`, `ieee80211_mark_rx_ba_filtered_frames()`, `ieee80211_send_bar()`, `ieee80211_manage_rx_ba_offl()`, inline `ieee80211_start_rx_ba_session_offl()`, inline `ieee80211_stop_rx_ba_session_offl()`, and `ieee80211_rx_ba_timer_expired()`.
- Rate-control API: `struct ieee80211_tx_rate_control`, `enum rate_control_capabilities`, `struct rate_control_ops`, inline `rate_supported()`, `rate_lowest_index()`, `rate_usable_index_exists()`, `rate_control_set_rates()`, `ieee80211_rate_control_register()`, and `ieee80211_rate_control_unregister()`.
- Channel and iftype helpers: inline `conf_is_ht20()`, `conf_is_ht40_minus()`, `conf_is_ht40_plus()`, `conf_is_ht40()`, `conf_is_ht()`, `ieee80211_iftype_p2p()`, `ieee80211_vif_type_p2p()`, `ieee80211_get_he_iftype_cap_vif()`, `ieee80211_get_he_6ghz_capa_vif()`, `ieee80211_get_eht_iftype_cap_vif()`, and `ieee80211_get_uhr_iftype_cap_vif()`.
- RSSI, timestamp, WoWLAN, radiotap, P2P, and TDLS helpers: `ieee80211_update_mu_groups()`, `ieee80211_enable_rssi_reports()`, `ieee80211_disable_rssi_reports()`, `ieee80211_ave_rssi()`, `ieee80211_calculate_rx_timestamp()`, `ieee80211_report_wowlan_wakeup()`, `ieee80211_tx_prepare_skb()`, `ieee80211_parse_tx_radiotap()`, `struct ieee80211_noa_data`, `ieee80211_parse_p2p_noa()`, `ieee80211_update_p2p_noa()`, `ieee80211_tdls_oper_request()`, `ieee80211_reserve_tid()`, and `ieee80211_unreserve_tid()`.
- TXQ scheduling and airtime scheduling: `ieee80211_tx_dequeue()`, inline `ieee80211_tx_dequeue_ni()`, `ieee80211_handle_wake_tx_queue()`, `ieee80211_next_txq()`, `ieee80211_txq_schedule_start()`, deprecated no-op inline `ieee80211_txq_schedule_end()`, internal export `__ieee80211_schedule_txq()`, inline `ieee80211_schedule_txq()`, inline `ieee80211_return_txq()`, `ieee80211_txq_may_transmit()`, and `ieee80211_txq_get_depth()`.
- NAN, FILS, unsolicited probe response, BSS color, MLO link, TTLM, OMI, and final misc helpers: `ieee80211_nan_func_terminated()`, `ieee80211_nan_func_match()`, `ieee80211_nan_sched_update_done()`, `ieee80211_calc_rx_airtime()`, `ieee80211_calc_tx_airtime()`, `ieee80211_get_fils_discovery_tmpl()`, `ieee80211_get_unsol_bcast_probe_resp_tmpl()`, `ieee80211_obss_color_collision_notify()`, inline `ieee80211_is_tx_data()`, `ieee80211_set_active_links()`, `ieee80211_set_active_links_async()`, `ieee80211_send_teardown_neg_ttlm()`, inline `ieee80211_chan_width_to_rx_bw()`, `ieee80211_prepare_rx_omi_bw()`, `ieee80211_finalize_rx_omi_bw()`, channel-context emulation helpers, `ieee80211_vif_nan_started()`, and `ieee80211_encrypt_tx_skb()`.

## Control Flow

Most declarations in this chunk have no in-header body; runtime behavior is implemented elsewhere in mac80211. The visible inline control flow is small but important:

- `ieee80211_iterate_active_interfaces()` ORs `IEEE80211_IFACE_ITER_ACTIVE` into caller-supplied iteration flags and delegates to `ieee80211_iterate_interfaces()`, which is declared outside this chunk.
- `for_each_interface`, `for_each_active_interface`, and `for_each_station` are cursor-style macros around hidden iteration helpers. The first call passes `NULL` as the previous object, then each loop iteration passes the prior object to fetch the next one.
- `ieee80211_iterate_active_interfaces_mtx()` and `ieee80211_iterate_stations_mtx()` expand those iterators under the wiphy mutex and invoke the caller callback for each matching object.
- `ieee80211_start_rx_ba_session_offl()` and `ieee80211_stop_rx_ba_session_offl()` validate `tid < IEEE80211_NUM_TIDS` with `WARN_ON()`; start passes `tid` to `ieee80211_manage_rx_ba_offl()`, while stop encodes teardown by passing `tid + IEEE80211_NUM_TIDS`.
- The rate helper path scans supported legacy bitrates. `rate_supported()` checks `sta == NULL` or `sta->deflink.supp_rates[band] & BIT(index)`. `rate_lowest_index()` returns the first supported index and warns/falls back to 0 if none is found. `rate_usable_index_exists()` returns a boolean after the same scan.
- Channel helper predicates inspect `conf->chandef.width` and, for 40 MHz sideband helpers, compare `center_freq1` with `chandef.chan->center_freq`.
- `ieee80211_iftype_p2p()` rewrites station/AP iftypes to P2P client/GO only when the `p2p` flag is true; all other iftypes pass through unchanged. The vif/capability helpers use this normalized iftype before calling capability lookup helpers declared in earlier chunks or dependent headers.
- `ieee80211_tx_dequeue_ni()` wraps `ieee80211_tx_dequeue()` with `local_bh_disable()`/`local_bh_enable()` for process context.
- `ieee80211_txq_schedule_end()` is intentionally empty and marked deprecated. `ieee80211_schedule_txq()` and `ieee80211_return_txq()` both delegate to `__ieee80211_schedule_txq()`, with `schedule` forcing true and `return` forwarding the caller's `force` argument.
- `ieee80211_is_tx_data()` reads `IEEE80211_SKB_CB(skb)` and the 802.11 header at `skb->data`, returning true if hardware 802.11 encapsulation is requested or the frame-control field is a data frame.
- `ieee80211_chan_width_to_rx_bw()` maps nl80211 channel widths to `enum ieee80211_sta_rx_bandwidth`; an unknown width warns once and falls through to 20 MHz.

The documented but out-of-line flows include multi-step BA setup/teardown callbacks, active-link switching sequences that call driver link/channel/key hooks, TXQ scheduling acquisition/return cycles, RX OMI prepare/finalize sequencing, TID reservation flushing and blocking from `sta_state`, and connection-loss/channel-switch notifications into cfg80211/user space.

## State And Invariants

- Iterator APIs expose live mac80211 interface, station, key, and channel-context state. Their comments define lock/context requirements: some versions require RCU, some require the wiphy mutex, and atomic callbacks must not sleep.
- Station pointers returned by lookup helpers are RCU-protected. Passing `NULL` as `localaddr` to `ieee80211_find_sta_by_ifaddr()` is explicitly unreliable when the same remote address can exist on multiple logical stations.
- BA session state remains managed by mac80211 even when drivers initiate or acknowledge TX/RX aggregation setup and teardown. TID values must be in range; the offloaded RX BA inline wrappers enforce this before queuing management work.
- Power-save state includes explicit driver/mac80211 handoff: `ieee80211_sta_block_awake()` lets a driver keep mac80211 treating a station as asleep until hardware queues are drained; EOSP helpers require consistent use of status paths and correct buffered-frame accounting.
- Airtime state feeds TXQ fairness. Drivers report TX/RX airtime with `ieee80211_sta_register_airtime()` and can query AQL/TXQ scheduler eligibility through `ieee80211_txq_airtime_check()` and `ieee80211_txq_may_transmit()`.
- `struct rate_control_ops` defines the callback contract for external rate-control algorithms, including global allocation/free, per-station allocation/free, initial/update callbacks, TX status reporting, rate selection, debugfs integration, and expected-throughput reporting.
- `struct ieee80211_tx_rate_control` carries mutable selection inputs and outputs for rate algorithms: hardware, supported band, BSS config, skb control block, optional reported rate, RTS/short-preamble flags, legacy/MCS masks, and BSS mode.
- `struct ieee80211_noa_data` stores derived P2P Notice of Absence state: next TSF event, current absent bitmap, per-descriptor count, and adjusted start/duration/interval values.
- TXQ dequeue state has strict lifetime rules: `ieee80211_tx_dequeue()` must run under RCU with softirqs disabled, and the RCU critical section must last through frame handling because `skb->cb` may contain RCU-protected pointers.
- MLO active-link state is constrained to client mode here; `active_links` must be a subset of `vif->valid_links`, and synchronous updates may call back into the driver while holding the wiphy mutex.
- RX OMI bandwidth state is two-phase. If prepare returns true, the driver must eventually call finalize, including after hardware restart. Narrowing is finalized later; widening can happen during prepare.

## Dependencies

- This chunk depends on earlier definitions in `mac80211.h` for core public structs, enums, flags, and helper declarations such as `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_sta`, `struct ieee80211_link_sta`, `struct ieee80211_txq`, `struct ieee80211_tx_info`, `struct ieee80211_rx_status`, `IEEE80211_IFACE_ITER_ACTIVE`, `IEEE80211_NUM_TIDS`, `IEEE80211_TX_CTL_HW_80211_ENCAP`, and `IEEE80211_SKB_CB()`.
- It depends on cfg80211/nl80211 types and constants such as `enum nl80211_band`, `enum nl80211_iftype`, `enum nl80211_chan_width`, `enum nl80211_cqm_rssi_threshold_event`, `enum nl80211_tdls_operation`, `enum nl80211_nan_func_term_reason`, `struct cfg80211_chan_def`, `struct cfg80211_wowlan_wakeup`, and `struct cfg80211_nan_match_params`.
- It depends on common kernel primitives and networking types including `struct sk_buff`, `struct work_struct`, `struct delayed_work`, `struct net_device`, `struct device`, `struct dentry`, `gfp_t`, fixed-width integer typedefs, `BIT()`, `WARN_ON()`, `WARN_ON_ONCE()`, `fallthrough`, `local_bh_disable()`, and RCU/wiphy locking conventions.
- Capability helpers called by inline wrappers, including `ieee80211_get_he_iftype_cap()`, `ieee80211_get_he_6ghz_capa()`, `ieee80211_get_eht_iftype_cap()`, and `ieee80211_get_uhr_iftype_cap()`, are outside this visible range.
- Runtime implementations are in mac80211 subsystems outside the header, likely interface/station management, key management, channel context handling, aggregation, MLME, rate control, TXQ/airtime scheduler, P2P, TDLS, NAN, MLO, and driver operation glue.

## Risks

- Context mistakes are the main hazard. Several APIs have strict RCU, wiphy mutex, softirq, process-context, hard-IRQ, or "no driver locks held" requirements; violating them can lead to use-after-free, deadlock, sleeping-in-atomic bugs, or lost driver callbacks.
- Iterator macros hide locking assumptions. The `_mtx` variants require the wiphy mutex, while atomic variants require non-sleeping callbacks; callback code that assumes the wrong context can break under real driver concurrency.
- Station lookup with ambiguous local address is explicitly unsafe. Using `ieee80211_find_sta_by_ifaddr()` with `localaddr == NULL` can select the wrong STA in multi-BSSID or multi-link scenarios.
- BA and EOSP flows are sequencing-sensitive. Drivers must coordinate hardware readiness callbacks, TID validity, filtered TX status, buffered-frame bookkeeping, and EOSP closure or risk stalled aggregation, reordered RX frames, incorrect power-save delivery, or peer-visible protocol errors.
- TXQ scheduler use is stateful. Drivers must not run multiple scheduling rounds concurrently, must return TXQs acquired with `ieee80211_next_txq()`, and must preserve RCU protection through dequeued skb handling.
- `ieee80211_txq_get_depth()` explicitly returns potentially incoherent frame and byte counts, so consumers cannot treat the two values as an atomic snapshot.
- MLO active-link switching and RX OMI bandwidth changes call back into drivers and interact with channel contexts, station links, group keys, TDLS teardown, and hardware restart recovery. Partial sequencing can leave links, keys, or bandwidth state inconsistent.
- Inline helpers dereference fields without local null checks, for example `conf->chandef.chan`, `vif`, `sta->deflink`, `skb->data`, and `IEEE80211_SKB_CB(skb)`. Callers must satisfy the surrounding mac80211 invariants.

## Unresolved Cross-Chunk References

- The chunk begins inside documentation for `ieee80211_iterate_active_interfaces()`. The declaration of `ieee80211_iterate_interfaces()` and the start of that comment are in the previous chunk.
- Earlier chunks define most structs, enums, constants, feature flags, and driver callback contracts referenced here, including `struct ieee80211_ops`, interface iteration flags, VIF/link/STA layout, TX/RX status fields, TXQ ownership rules, and capability objects.
- Implementations of all non-inline declarations are outside this header; this chunk only exposes contracts and therefore cannot confirm exact locking internals, allocation failures, notification ordering, or side effects.
- The active-link switching comment references driver operations such as `change_vif_links`, `unassign_vif_chanctx`, `assign_vif_chanctx`, and `change_sta_links`; their declarations and semantics are earlier in the file.
- The OMI finalize comment says "See `ieee80211_client_prepare_rx_omi_bw()`", while the visible API name is `ieee80211_prepare_rx_omi_bw()`. Whether this is a stale documentation name or an external/internal symbol requires checking adjacent implementation code.
- The file ends in this chunk at `#endif /* MAC80211_H */`, so there is no following chunk for additional declarations in this header.
