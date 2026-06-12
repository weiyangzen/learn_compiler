# Chunk Research: chunk_f195ca853cce_0002

Source: `sources/linux/drivers/net/wireless/ath/ath12k/mac.c`
Line range: 9391-15245

## Scope Notes

This chunk starts inside the tail of `ath12k_mac_add_p2p_noa_ie()` and covers the late MAC-layer implementation: TX link/address selection, radio start/stop, vdev/interface lifecycle, channel context handling, regulatory TPC, bitrate masks, survey/statistics, ROC, channel/rate setup, wiphy registration, MLO group setup/teardown, mac80211 hw allocation/destruction, and STA keepalive. It does not include the earlier definitions for many helpers used here, nor the final per-file merged report.

## APIs and Entry Points

- Exported TX/MLO helpers: `ath12k_mac_add_p2p_noa_ie()`, `ath12k_mlo_mcast_update_tx_link_address()`, `ath12k_mac_get_tx_link()`.
- Core lifecycle mac80211 ops: `ath12k_mac_op_start()`, `ath12k_mac_op_stop()`, `ath12k_mac_op_add_interface()`, `ath12k_mac_op_remove_interface()`, `ath12k_mac_op_update_vif_offload()`, `ath12k_mac_op_configure_filter()`, `ath12k_mac_op_get_antenna()`, `ath12k_mac_op_set_antenna()`.
- Aggregation/channel ops: `ath12k_mac_op_ampdu_action()`, `ath12k_mac_op_add_chanctx()`, `ath12k_mac_op_remove_chanctx()`, `ath12k_mac_op_change_chanctx()`, `ath12k_mac_op_assign_vif_chanctx()`, `ath12k_mac_op_unassign_vif_chanctx()`, `ath12k_mac_op_switch_vif_chanctx()`.
- Runtime controls: `ath12k_mac_op_set_rts_threshold()`, `ath12k_mac_op_set_frag_threshold()`, `ath12k_mac_wait_tx_complete()`, `ath12k_mac_op_flush()`, `ath12k_mac_op_set_bitrate_mask()`, `ath12k_mac_op_reconfig_complete()`, `ath12k_mac_op_get_survey()`, `ath12k_mac_op_sta_statistics()`, `ath12k_mac_op_link_sta_statistics()`, `ath12k_mac_op_remain_on_channel()`, `ath12k_mac_op_cancel_remain_on_channel()`, `ath12k_mac_op_set_rekey_data()`.
- Registration/allocation APIs: `ath12k_mac_register()`, `ath12k_mac_unregister()`, `ath12k_mac_allocate()`, `ath12k_mac_destroy()`, `ath12k_mac_mlo_setup()`, `ath12k_mac_mlo_teardown()`, `ath12k_mac_vif_set_keepalive()`.
- Important static helpers in this range include vdev creation/deletion/start/restart plumbing, MBSSID argument setup, 11d scan start/stop, channel switch iteration, 6 GHz TPC calculations, bitrate-mask validation/programming, interface-combination allocation/cleanup, per-radio channel/rate setup, and `ath12k_mac_hw_register()`.

## Control Flow

### TX Link and Address Translation

- `ath12k_mac_add_p2p_noa_ie()` appends AP P2P NoA data to probe responses only, protected by `ar->data_lock`; it uses `pskb_expand_head(..., GFP_ATOMIC)` and silently skips appending on allocation failure.
- `ath12k_mlo_mcast_update_tx_link_address()` rewrites 802.11 header address 2 from `vif->link_conf[link_id]->addr` unless the packet is hardware 802.11-encapped.
- `ath12k_mac_get_tx_link()` chooses a transmit link for non-station, non-MLO STA, and MLO STA cases. For non-MLO peers on an MLO AP path it forces the peer default link and rewrites A2/A3. For MLO peers it sends data and HW-encap frames to `ahsta->assoc_link_id` for firmware link selection, while management frames may be translated to per-link RA/TA/BSSID addresses using `sta->link[link]` and `vif->link_conf[link]`.

### Radio Start and Stop

- `ath12k_mac_op_start()` drains existing TX, transitions `ah->state` from `OFF` to `ON` or `RESTARTING` to `RESTARTED`, and starts every radio under `ah->hw_mutex`. Invalid states reset to `OFF` and return `-EINVAL`.
- `ath12k_mac_start()` configures firmware pdev params for PMF QoS, dynamic bandwidth, ARP AC override, DFS phyerr offload, PPDU stats, mesh multicast, antenna masks, channel list, monitor status filter, LRO config, and optional idle power save. It resets per-radio vdev/peer counters and publishes `ab->pdevs_active[ar->pdev_idx]` via RCU.
- On start failure after earlier radios succeeded, `ath12k_mac_op_start()` calls `ath12k_mac_stop()` for already-started radios in reverse.
- `ath12k_mac_op_stop()` drains TX, sets state `OFF`, and stops each radio.
- `ath12k_mac_stop()` disables monitor status filtering, clears CAC, cancels scan/regulatory/rfkill/11d work, completes pending 11d waits, frees PPDU stats and pending regulatory channel-list args, removes the RCU active pdev pointer, synchronizes RCU, and zeroes pending management TX.

### VDEV and Interface Lifecycle

- `ath12k_mac_op_add_interface()` only initializes `ath12k_vif`/default link state, default queues, UAPSD support, and WMI vdev type/subtype. Vdev creation is intentionally deferred until channel assignment or scan, because multi-radio/MLO placement is not known at add-interface time.
- `ath12k_mac_assign_vif_to_vdev()` selects an `ath12k` radio from `ctx`, cleans up scan vdevs on matching radios, handles reassignment if an unstarted vdev exists on another radio, assigns/creates a link vif, and flushes cached BSS/TX/key configuration after creation.
- `ath12k_mac_vdev_create()` allocates a vdev ID from `ab->free_vdev_map`, copies the link or vif address to `arvif->bssid`, creates the WMI vdev, updates per-radio/global vdev maps, links `arvif` into `ar->arvifs`, sets offload modes and NSS, initializes DP link-vif fields, then runs type-specific setup:
  - AP: may create a DP peer, creates a firmware default peer, configures kickout, and stops all 11d scans.
  - STA: programs wake/PS parameters and may move 11d state to `PREPARING`.
  - Monitor: marks monitor vdev state.
- `ath12k_mac_vdev_delete()` sends WMI vdev delete, waits for completion, frees vdev maps, clears monitor state, removes list membership, cleans peers/key cache/management TX references, releases DP bank profile, recalculates txpower, and clears `arvif->ar`.
- `ath12k_mac_op_remove_interface()` releases all cached link configs, aborts any active scan tied to the link, calls earlier-chunk link-interface removal, and unassigns each created link-vif.

### 11d, Offload, and RFKill

- `ath12k_mac_update_vif_offload()` programs TX encap and RX decap WMI vdev params from `vif->offload_flags`, raw-mode state, and interface type; unsupported failures clear the mac80211 offload flag.
- `ath12k_mac_11d_scan_start()` starts firmware 11d scan only when no user regdom exists, no 11d scan is already active, firmware advertises 11d offload, and no AP vdev is active on the SoC. It completes `completed_11d_scan` if `PREPARING` cannot become `RUNNING`.
- `ath12k_mac_11d_scan_stop()` and `_stop_all()` stop active 11d scans and reset scan state/completions.
- `ath12k_mac_rfkill_config()` encodes GPIO pin/config/active level into `WMI_PDEV_PARAM_HW_RFKILL_CONFIG`; `ath12k_mac_rfkill_enable_radio()` toggles `WMI_PDEV_PARAM_RFKILL_ENABLE`.

### Channel Context and VDEV Start

- `ath12k_mac_op_add_chanctx()` and `_remove_chanctx()` map a channel context to a radio, update `ar->rx_channel` under `data_lock`, and invalidate `ar->chan_tx_pwr`.
- `ath12k_mac_vdev_start_restart()` builds a `wmi_vdev_start_req_arg` from mac80211 channel context, link config, MBSSID metadata, AP radar/passive flags, MLO partner info, and stream counts. It sends WMI start/restart, waits for setup completion, optionally sends 6 GHz TPC power, increments `num_started_vdevs`, marks CAC running for usable DFS AP contexts, and applies TX beamforming config.
- `ath12k_mac_check_down_grade_phy_mode()` downgrades EHT phymodes to HE if the current iftype lacks EHT capability in the per-band iftype data.
- `ath12k_mac_mlo_get_vdev_args()` adds started partner links to WMI ML args when starting a multilink vdev; it uses `ahvif->links_map`, per-link `link_conf`, partner vdev IDs, hw link IDs, and link addresses.
- `ath12k_mac_update_vif_chan()` handles channel width/radar/puncturing changes or channel switches. Started and up vdevs use restart; down vdevs stop/start. It updates STA peer puncturing width, defers AP VDEV_UP during CSA until beacon templates are current, otherwise refreshes beacon templates and sends VDEV_UP. Internal monitor vdevs are restarted after non-monitor channel moves.
- `ath12k_mac_op_assign_vif_chanctx()` assigns/creates a link vdev, parses 6 GHz STA TPE if needed, handles delayed vdev-start targets, starts monitor vdevs through monitor-specific helpers, or starts ordinary vdevs.
- `ath12k_mac_op_unassign_vif_chanctx()` does not delete the vdev. It stops monitor vdevs, disassociates and stops non-STA/non-monitor vdevs, resets STA 11d `PREPARING` state, and aborts a running scan associated with the link.
- `ath12k_mac_op_switch_vif_chanctx()` rejects cross-radio switches and delegates same-radio changes to `ath12k_mac_update_vif_chan()`.

### Regulatory TPC and Channel Tables

- 6 GHz TPC helpers compute power level counts, lowest channel center frequency, EIRP/PSD segment frequencies, and per-segment max power.
- `ath12k_mac_parse_tx_pwr_env()` parses `bss_conf->tpe` for a regulatory client type and fills `arvif->reg_tpc_info` as PSD or non-PSD power, capping counts to 320 MHz/mac limits.
- `ath12k_mac_fill_reg_tpc_info()` combines local regulatory channel power, AP TPE, local power constraint, firmware max allowed power, PSD/EIRP conversion, and AP power type into WMI TPC payload state.
- `ath12k_mac_setup_channels_rates()` duplicates static 2/5/6 GHz channel/rate tables per radio, disables channels outside firmware/regulatory frequency ranges, merges split-MAC bands into common wiphy bands, updates `ar->freq_range`, and sets `ah->use_6ghz_regd` when 6 GHz is present.

### Runtime Controls, Rates, and Statistics

- RTS threshold updates are applied as WMI vdev params to one radio or all radios. All-radio failure attempts to restore previous per-radio thresholds.
- Fragmentation threshold always returns `-EOPNOTSUPP`, documenting that firmware does not support reliable fragmentation and mac80211 software fragmentation is unsuitable.
- Flush waits for DP data pending count and management TX pending count, unless mac80211 requested drop. VIF-scoped flush walks `ahvif->links_map`.
- Bitrate mask handling distinguishes single legacy rate, single NSS full-rate masks, and fixed VHT/HE/EHT MCS cases. It programs WMI fixed-rate/NSS/LDPC/GI/LTF params and queues station rate-control updates or disables peer fixed-rate overrides.
- Reconfig completion on restart moves `RESTARTED` to `ON`, wakes queues, reapplies current country if needed, completes reset accounting, and forces STA disconnects for active infrastructure STA vdevs to avoid PN mismatch.
- Survey retrieval maps a flat channel index across 2/5/6 GHz bands, fetches fresh BSS channel info when possible, copies `ar->survey[idx]`, and marks in-use channel.
- STA statistics pull DP peer rate/duration/retry stats, optional firmware RSSI stats, chain RSSI, noise-floor conversion, and link-specific stats for MLO link station reporting.
- ROC creates or reuses a scan vdev on the selected radio, sets scan state to ROC, sends a one-channel passive scan with dwell/max time, waits for on-channel completion, and schedules scan timeout. Cancel clears ROC notify, aborts scan, cancels timeout, and flushes cleanup work.
- Rekey data copies KCK/KEK and big-endian replay counter into per-vif offload state.

### Registration, Allocation, and MLO

- Interface-combination setup builds per-radio and global `ieee80211_iface_combination` structures, optionally exposing `wiphy->radio` entries for multi-radio wiphys. Cleanup frees nested limits and arrays.
- `ath12k_mac_hw_register()` loops radios to set MAC addresses, channel/rate/capability state, max stations, antenna masks, raw/monitor/6 GHz flags, and MBSSID capacity. It then fills wiphy/mac80211 capabilities, MLO flags/caps when `ag->mlo_capable`, cipher suites, ext features, queue sizing, offload support, regulatory init, WoW init, boot regulatory completions, `ieee80211_register_hw()`, post-register regd/current-country updates, firmware stats, and debugfs.
- Error paths in `ath12k_mac_hw_register()` unregister hw if needed, clean interface combinations, clean per-radio registration allocations, and clear `SET_IEEE80211_DEV`.
- `ath12k_mac_setup()` initializes per-radio WMI pointer, chainmask counts, scan/11d state, locks, lists, completions, works, management TX queue, and monitor flags.
- `__ath12k_mac_mlo_setup()` builds partner link IDs from every device/radio in `ath12k_hw_group`, excluding self, sends WMI MLO setup, and waits for completion. Teardown skips recovery and avoids WMI teardown when there are no partner links.
- `ath12k_mac_mlo_setup()` walks all allocated hw/radios and rolls back earlier setup on failure; `ath12k_mac_mlo_teardown()` walks all and logs teardown failures.
- `ath12k_mac_allocate()` counts radios across devices, sets each device's default vdev bitmap and channel counter frequency, groups all radios into one `ieee80211_hw` when MLO-capable or one radio per hw otherwise, allocates hw objects, records them in `ag`, and rolls back created hw objects on failure.
- `ath12k_mac_destroy()` clears each pdev's `ar` pointer, frees each mac80211 hw, and clears group hw slots.
- `ath12k_mac_vif_set_keepalive()` sends WMI STA keepalive only for STA vdevs when firmware advertises the service.

## State and Synchronization

- Wiphy lock is asserted for nearly all mac80211 callbacks and many helpers; `ah->hw_mutex` serializes hw start/stop state transitions and per-radio start/stop.
- `ar->data_lock` protects mutable per-radio data such as AP NoA, `ar->arvifs` list updates in create/delete, scan fields, `rx_channel`, PPDU/regulatory queues, and station changed bits.
- RCU/wiphy dereference is used for `vif->link_conf[]`, `sta->link[]`, `ahvif->link[]`, and active pdev publication/removal. `ath12k_mac_stop()` calls `synchronize_rcu()` after clearing `pdevs_active`.
- Completion objects coordinate WMI asynchronous operations: vdev setup/delete, MLO setup, 11d scan, survey requests, peer delete, install key, scan phases, and regulatory updates.
- Global/per-radio resource maps include `ab->free_vdev_map`, `ar->allocated_vdev_map`, `ab->free_vdev_stats_id_map`, `ar->num_created_vdevs`, `ar->num_started_vdevs`, `ar->num_peers`, monitor flags, scan state, 11d state, and regulatory power structs.
- DP state touched here includes `ah->dp_hw` peer list/lock, per-base DP peer list, TX descriptor used lists, vdev bank profile release, `ar->dp.num_tx_pending`, peer rate/RSSI stats, and AP DP peer creation.

## Dependencies

- mac80211/cfg80211 APIs: `ieee80211_alloc_hw()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, channel context callbacks, station iteration, wiphy locks/radios/features, survey/station info fields, remain-on-channel scans, MBSSID/MLO link configuration, TPE parsing fields, and regulatory channel helpers.
- WMI layer: pdev/vdev set params, vdev create/delete/start/up, peer params, 11d scan commands, MLO setup/teardown, STA keepalive, BSS channel survey, current-country, WoW, RFKill, TPC power, and firmware service maps.
- DP layer: RX monitor filter setup, PPDU stats request/list, TX flush wait queues, AMPDU start/stop, peer create/delete/find, peer rate/stat collection, vdev TX attach, bank profile release, and descriptor reference cleanup.
- Earlier `mac.c` helpers are required for channel/radio selection, vif/link allocation and removal, peer association/disassociation, scan start/stop/complete, key setting/cache, beacon templates, TX power recalculation, antenna setting, capability setup, bitrate MCS counters/max-NSS helpers, and monitor vdev operations.
- Other ath12k modules provide regulatory data, hardware params, core max station/peer limits, debugfs filters/register, firmware stats, group mappings, and hardware pdev/radio metadata.

## Risks and Edge Cases

- The line range begins mid-function, so callers/signature context for `ath12k_mac_add_p2p_noa_ie()` is cross-chunk.
- `ath12k_mac_vdev_create()` returns immediately on `ath12k_wmi_vdev_create()` failure instead of going through the common `err` label. At that point `arvif->ar` and `arvif->vdev_id` have already been assigned, while maps/list membership are not yet updated. Consumers must tolerate a failed create leaving partial fields until reassignment.
- Vdev cleanup symmetry is complex: WMI vdev create/delete, peer create/delete, DP peer creation, list membership, vdev/stat bitmaps, monitor flags, DP bank profile, key cache, TX management IDR references, and txpower recalculation are spread across several labels/functions.
- 6 GHz TPC helpers dereference channels returned by `ieee80211_get_channel()` without local NULL checks. This assumes the computed center frequencies always correspond to registered channels for the wiphy.
- `ath12k_mac_fill_reg_tpc_info()` reads `bss_conf` from `ath12k_mac_get_link_bss_conf()` without checking NULL in this chunk, unlike several other link-conf users.
- `ath12k_mac_parse_tx_pwr_env()` uses bitwise `|` for boolean validity aggregation. It works for boolean-like fields but is visually easy to misread during translation.
- `ath12k_mac_setup_channels_rates()` has a suspicious cleanup assignment in the 5 GHz split-MAC error path: after freeing the 6 GHz channel array, it sets `ar->mac.sbands[NL80211_BAND_2GHZ].channels = NULL` again rather than clearing the 6 GHz pointer.
- Several multi-radio operations aggregate or expose max capabilities across radios, but some runtime paths still use radio 0 or `deflink` only (`configure_filter`, ROC cancel, set rekey data, bitrate mask setup). Cross-chunk validation is needed to know whether this is intentional for non-MLO-only paths or incomplete MLO support.
- `ath12k_mac_get_tx_link()` assumes data/HW-encap MLO STA frames can be sent through the association link and leaves link selection/address translation to firmware. Any firmware contract change would affect TX correctness.
- `ath12k_mac_mlo_setup()` rollback uses nested loop variables after a failed `for_each_ar()` loop; the reverse teardown loop depends on the current values of `i` and `j` at failure and should be preserved carefully.
- `ath12k_mac_11d_scan_start()` can complete `completed_11d_scan` from the common `fin` path when it cannot actually start. Callers waiting on `PREPARING` must interpret completion with state reset to `IDLE`.
- `ath12k_mac_op_set_rts_threshold()` restores previous thresholds only for radios before the failed one; the failed radio may have partially applied params before returning an error from `ath12k_set_vdev_param_to_all_vifs()`.
- `ath12k_mac_op_remain_on_channel()` may create/reuse scan vdev state and then hit allocation or scan-start failures; scan state is reset on scan-start failure, but newly created scan vdevs are retained by design as an optimization.
- Monitor support is advertised then masked after `ieee80211_register_hw()` when unsupported, explicitly accepting a brief race window.
- Many WMI calls log warnings but continue (`ath12k_mac_update_vif_offload()`, RTS threshold per-vdev setup during create, TPC send after start, TXBF config), so partial firmware programming is a normal visible outcome.

## Unresolved Cross-Chunk References

- Earlier chunk definitions needed for full behavior: `ath12k_mac_get_link_bss_conf()`, `ath12k_mac_get_tx_arvif()`, `ath12k_mac_is_ml_arvif()`, `ath12k_mac_assign_link_vif()`, `ath12k_mac_unassign_link_vif()`, `ath12k_mac_remove_link_interface()`, `ath12k_mac_select_scan_device()`, `ath12k_mac_find_link_id_by_ar()`, `ath12k_get_ar_by_ctx()`, `ath12k_get_ar_by_vif()`, `ath12k_mac_get_ar_by_chan()`, monitor vdev helpers, scan helpers, beacon-template helpers, txpower/key/cache helpers, station/peer association helpers, and bitrate MCS counting/max-NSS helpers.
- WMI event handlers that complete `vdev_setup_done`, `vdev_delete_done`, `mlo_setup_done`, `bss_survey_done`, scan completions, peer delete, install key, and regulatory completions are outside this chunk.
- Struct definitions for `ath12k`, `ath12k_hw`, `ath12k_base`, `ath12k_vif`, `ath12k_link_vif`, `ath12k_sta`, `ath12k_link_sta`, DP peer/link-vif structs, WMI args, hardware params, and regulatory/TPC structs are outside this chunk.
- The mac80211 ops table that wires these exported callbacks to the kernel is outside this line range.
- The source of firmware service flags and hardware params (`svc_map`, `hw_params`, `pdev->cap`, `hal_reg_cap`, group MLO capabilities) is outside this chunk.
- Actual DP/WMI implementations for monitor filters, vdev/peer commands, scans, RFKill, TPC, MLO, WoW, keepalive, firmware stats, and channel survey are outside this file chunk.
