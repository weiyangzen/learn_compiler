# Chunk Research: chunk_2ffbe3ab9308_0003

Source path: `sources/linux/net/wireless/nl80211.c`
Line range: 18683-23040

## Scope

This chunk covers the end of nl80211 command-handler definitions, the generic nl80211 family operation table and pre/post dispatch hooks, SAR command parsing, and the notification/event emission layer for scan, regulatory, MLME, station, CQM, radar/channel, WoWLAN, TDLS, external-auth, EPCS, NAN, and module init/exit paths.

The slice starts inside the tail of `nl80211_set_ttlm()` before defining `nl80211_assoc_ml_reconf()` and ends at `nl80211_exit()`. It does not include most command handler implementations referenced by the operation table; those are earlier chunks.

## APIs And Entry Points

- Command handlers defined locally:
  - Tail of `nl80211_set_ttlm()` validates connected station/P2P-client state, requires both downlink and uplink TTLM attrs, copies fixed-size link maps, and calls `rdev_set_ttlm()`.
  - `nl80211_assoc_ml_reconf()` accepts MLO add/remove link requests for connected station/P2P-client devices, parses `NL80211_ATTR_MLO_LINKS` through `nl80211_process_links()`, validates add/remove masks against `wdev->valid_links`, optionally copies associated MLD extended capability operations, calls `cfg80211_assoc_ml_reconf()`, and drops all temporary BSS references.
  - `nl80211_epcs_cfg()` gates EPCS configuration to connected station/P2P-client devices and calls `rdev_set_epcs()`.
  - `nl80211_set_sar_specs()` and `nl80211_set_sar_sub_specs()` parse nested SAR specs, validate SAR type and frequency range indices against `wiphy.sar_capa`, reject duplicate range entries, allocate a flexible `cfg80211_sar_specs`, set `rdev->cur_cmd_info`, and call `rdev_set_sar_specs()`.

- Generic netlink dispatch infrastructure:
  - `NL80211_FLAG_*`, `INTERNAL_FLAG_SELECTORS`, `enum nl80211_internal_flags_selector`, `nl80211_internal_flags[]`, and `IFLAGS()` encode per-command requirements compactly.
  - `nl80211_pre_doit()` resolves the requested `wiphy`, `wireless_dev`, or `net_device` from netlink attrs, takes RTNL and optionally the wiphy mutex, stores resolved objects in `info->user_ptr[]`, checks running state, validates MLO link-id usage, and rejects MLO for commands marked unsupported.
  - `nl80211_post_doit()` releases held references/locks and clears sensitive netlink payloads for commands using `NL80211_FLAG_CLEAR_SKB`.
  - `nl80211_ops[]` contains the full-size op for `NL80211_CMD_GET_WIPHY`; `nl80211_small_ops[]` registers most nl80211 commands and maps each to command handlers, permissions, validation flags, and internal dispatch flags.
  - `nl80211_fam` binds the policy, pre/post hooks, operation arrays, multicast groups, namespace behavior, reserved command start, and `parallel_ops = true`.

- Notification and exported cfg80211 APIs:
  - Config notifications: `nl80211_notify_wiphy()`, `nl80211_notify_iface()`.
  - Scan notifications: `nl80211_add_scan_req()`, `nl80211_prep_scan_msg()`, `nl80211_prep_sched_scan_msg()`, `nl80211_send_scan_start()`, `nl80211_build_scan_msg()`, `nl80211_send_scan_msg()`, `nl80211_send_sched_scan()`.
  - Regulatory notifications: `nl80211_reg_change_event_fill()`, `nl80211_common_reg_change_event()`, `nl80211_send_beacon_hint_event()`.
  - MLME and connection notifications: `nl80211_send_mlme_event()`, `nl80211_send_rx_auth()`, `nl80211_send_rx_assoc()`, `nl80211_send_deauth()`, `nl80211_send_disassoc()`, `cfg80211_rx_unprot_mlme_mgmt()`, `nl80211_send_auth_timeout()`, `nl80211_send_assoc_timeout()`, `nl80211_send_connect_result()`, `nl80211_send_roamed()`, `nl80211_send_port_authorized()`, `nl80211_send_disconnected()`, `cfg80211_links_removed()`, `nl80211_mlo_reconf_add_done()`, `nl80211_send_ibss_bssid()`, `cfg80211_assoc_comeback()`, `cfg80211_conn_failed()`, `cfg80211_ft_event()`, `cfg80211_external_auth_request()`, `cfg80211_update_owe_info_event()`.
  - Station and frame notifications: `cfg80211_new_sta()`, `cfg80211_del_sta_sinfo()`, `cfg80211_rx_spurious_frame()`, `cfg80211_rx_unexpected_4addr_frame()`, `nl80211_send_mgmt()`, `cfg80211_control_port_tx_status()`, `cfg80211_mgmt_tx_status_ext()`, `cfg80211_rx_control_port()`, `cfg80211_probe_status()`, `cfg80211_report_obss_beacon_khz()`.
  - CQM/rekey/PMKSA notifications: `cfg80211_prepare_cqm()`, `cfg80211_send_cqm()`, `cfg80211_cqm_rssi_notify()`, `cfg80211_cqm_rssi_notify_work()`, `cfg80211_cqm_txe_notify()`, `cfg80211_cqm_pktloss_notify()`, `cfg80211_cqm_beacon_loss_notify()`, `cfg80211_gtk_rekey_notify()`, `cfg80211_pmksa_candidate_notify()`.
  - Channel/radar/color notifications: `nl80211_ch_switch_notify()`, `cfg80211_ch_switch_notify()`, `cfg80211_incumbent_signal_notify()`, `cfg80211_ch_switch_started_notify()`, `cfg80211_bss_color_notify()`, `nl80211_radar_notify()`, `cfg80211_sta_opmode_change_notify()`, `cfg80211_schedule_channels_check()`.
  - WoWLAN and TDLS notifications under/config-dependent paths: `cfg80211_net_detect_results()`, `cfg80211_report_wowlan_wakeup()`, `cfg80211_tdls_oper_request()`.
  - Netlink lifecycle and ownership cleanup: `nl80211_netlink_notify()`, `nl80211_netlink_notifier`.
  - AP/EPCS/NAN notifications: `nl80211_send_ap_stopped()`, `cfg80211_epcs_changed()`, `cfg80211_next_nan_dw_notif()`, `cfg80211_nan_cluster_joined()`, `cfg80211_nan_ulw_update()`, `cfg80211_nan_channel_evac()`.
  - Module lifecycle: `nl80211_init()` registers `nl80211_fam` then the netlink notifier; `nl80211_exit()` unregisters both.

## Control Flow

The command-dispatch flow is centralized around the generic netlink family:

1. A user netlink command is matched against `nl80211_ops[]` or `nl80211_small_ops[]`.
2. `nl80211_pre_doit()` decodes `ops->internal_flags` through `nl80211_internal_flags[]`.
3. Depending on the flags, it looks up a wiphy or wdev/netdev, takes a netdev reference, checks whether the interface is up, validates MLO link-id constraints, and locks the wiphy unless `NL80211_FLAG_NO_WIPHY_MTX` is set.
4. The command-specific `.doit` callback runs using `info->user_ptr[0]` for `rdev` and `info->user_ptr[1]` for the selected netdev or wdev.
5. `nl80211_post_doit()` releases references and locks, and optionally zeroes the netlink payload for commands containing keying or credential material.

The operation table is mostly declarative but important control-flow data. It specifies admin permission style (`GENL_ADMIN_PERM` vs `GENL_UNS_ADMIN_PERM`), legacy validation relaxation (`GENL_DONT_VALIDATE_STRICT | GENL_DONT_VALIDATE_DUMP` on many commands), object prerequisites, RTNL needs, wiphy-mutex policy, MLO link-id rules, and sensitive payload clearing. Examples visible in this chunk include AP/beacon/channel/color commands requiring valid MLO link IDs, several key/PMK/connect/auth commands clearing their request SKBs, MAC ACL and ADD_TX_TS rejecting MLO, and radar detection avoiding the wiphy mutex while still requiring an up netdev and valid MLO link ID.

Notification flow is repeated throughout the second half of the chunk:

1. Allocate an skb with `nlmsg_new()`.
2. Add a generic netlink header with `nl80211hdr_put()`.
3. Encode object identifiers and event-specific attributes with `nla_put*()` or nested attribute helpers.
4. End the generic netlink message with `genlmsg_end()`.
5. Deliver either by multicast to an nl80211 multicast group or by unicast to an owner/registered netlink port.
6. On attribute/header failure, free the skb; some helpers use `genlmsg_cancel()` when a partially built header must be canceled.

Several helpers share event-building subroutines. Scan completion uses `nl80211_prep_scan_msg()`, scheduled scan uses `nl80211_prep_sched_scan_msg()`, MLME auth/assoc/deauth/disassoc wrappers share `nl80211_send_mlme_event()`, remain-on-channel and management-wait expiration share `nl80211_send_remain_on_chan_event()`, channel-switch completion/start share `nl80211_ch_switch_notify()`, and CQM events share `cfg80211_prepare_cqm()`/`cfg80211_send_cqm()` with temporary state stored in `skb->cb`.

## State And Data Effects

- `nl80211_pre_doit()` and `nl80211_post_doit()` manage transient command state in `genl_info.user_ptr[]`, RTNL state, wiphy mutex state, netdev references, and optional clearing of sensitive request payloads.
- `nl80211_assoc_ml_reconf()` constructs a temporary `cfg80211_ml_reconf_req`, accumulates an `add_links` bitmask from parsed link BSS entries, and always releases temporary BSS references before returning.
- `nl80211_set_sar_specs()` temporarily sets `rdev->cur_cmd_info` around the driver callback, then clears it even after the callback returns.
- Scan event helpers read `rdev->scan_req`/`rdev->int_scan_req` and encode current scan SSIDs, channels, IE data, flags, and scan-start TSF metadata. They intentionally ignore `nl80211_add_scan_req()` failures inside `nl80211_prep_scan_msg()` to send incomplete events anyway.
- `cfg80211_rx_unprot_mlme_mgmt()` rate-limits unprotected beacon reports by updating `wdev->unprot_beacon_reported` and suppressing repeats for 10 seconds.
- `cfg80211_links_removed()` asserts wiphy lock ownership, validates station/P2P-client MLO state, releases link BSS references with `cfg80211_wdev_release_link_bsses()`, clears bits from `wdev->valid_links`, and emits `NL80211_CMD_LINKS_REMOVED`.
- `cfg80211_ch_switch_notify()` updates channel state before emitting: station/P2P-client BSS association entries, mesh chandefs, AP/P2P-GO per-link chandef, or IBSS chandef. It then schedules channel checks and DFS channel updates.
- `cfg80211_cqm_rssi_notify()` updates `wdev->cqm_config` fields under RCU and queues `wdev->cqm_rssi_work`; `cfg80211_cqm_rssi_notify_work()` may call `cfg80211_cqm_rssi_update()` before emitting the notification.
- `nl80211_netlink_notify()` reacts to userspace netlink port release by marking scheduled scans owner-dead, queueing scheduled-scan stop work, unregistering MLME sockets, scheduling interface destroy/disconnect work, releasing peer measurement requests, deleting matching beacon registrations, and notifying regulatory code.
- `cfg80211_crit_proto_stopped()` consumes and clears `rdev->crit_proto_nlportid` before unicast notification.
- `cfg80211_nan_cluster_joined()` copies the cluster ID into `wdev->u.nan.cluster_id` before notifying either the NAN multicast group or the owning port.
- `nl80211_init()`/`nl80211_exit()` mutate global generic-netlink and netlink-notifier registration state.

Most other functions are event encoders: they do not directly change cfg80211 state, but they expose kernel/driver state to userspace through `NL80211_MCGRP_CONFIG`, `NL80211_MCGRP_SCAN`, `NL80211_MCGRP_REGULATORY`, `NL80211_MCGRP_MLME`, `NL80211_MCGRP_NAN`, or per-port unicasts.

## Dependencies

- Generic netlink and netlink APIs: `struct genl_family`, `struct genl_ops`, `struct genl_small_ops`, `nl80211hdr_put()`, `genl_register_family()`, `genl_unregister_family()`, `genlmsg_multicast_netns()`, `genlmsg_multicast_allns()`, `genlmsg_unicast()`, `netlink_register_notifier()`, `netlink_unregister_notifier()`, and `struct netlink_notify`.
- Netlink attribute APIs and policies: `nla_put*()`, `nla_parse_nested()`, `nla_for_each_nested()`, `nla_nest_start*()`, `nla_nest_end()`, `nla_reserve()`, `NL80211_ATTR_*`, nested SAR/WoWLAN/PMKSA/CQM constants, and `nl80211_policy` defined earlier.
- cfg80211 core types and callbacks: `cfg80211_registered_device`, `wireless_dev`, `cfg80211_scan_request_int`, `cfg80211_sched_scan_request`, `cfg80211_connect_resp_params`, `cfg80211_roam_info`, `cfg80211_cqm_config`, `cfg80211_wowlan_wakeup`, `cfg80211_external_auth_params`, `cfg80211_update_owe_info`, NAN schedule/channel structures, and many `rdev_*` wrappers.
- Cross-file synchronization and lifetime helpers: `rtnl_lock()`, `rtnl_unlock()`, `dev_hold()`, `dev_put()`, `wiphy_lock()`, `wiphy_unlock()`, `lockdep_assert_wiphy()`, `rcu_read_lock()`, `rcu_dereference()`, `wiphy_dereference()`, `spin_lock_bh()`, `list_for_each_entry_rcu()`, and workqueue APIs.
- 802.11 helpers and constants: `ieee80211_is_deauth()`, `ieee80211_is_disassoc()`, `ieee80211_is_beacon()`, `ieee80211_channel_to_khz()`, `KHZ_TO_MHZ()`, `WLAN_STATUS_*`, `WLAN_AKM_SUITE_SAE`, MLO link constants and bit helpers.
- Earlier local helper definitions: `nl80211_send_wiphy()`, `nl80211_send_iface()`, `nl80211_msg_put_channel()`, `nl80211_send_chandef()`, `nl80211_send_station()`, `nl80211_process_links()`, many `.doit` command handlers, and the multicast group array `nl80211_mcgrps`.
- External subsystems: regulatory code (`regulatory_netlink_notify()`, `reg_check_channels()`), DFS scheduling (`cfg80211_sched_dfs_chan_update()`), BSS association update/release helpers, CQM RSSI update helpers, PMSR release, MLME socket unregister, and tracing macros.

## Risks And Invariants

- The internal flag selector system is a correctness boundary. Every flag combination used in the op table must appear in `INTERNAL_FLAG_SELECTORS`; otherwise `IFLAGS()` falls through to `__missing_selector()` and should fail link/build. Adding a command with the wrong selector changes object lookup, locking, MLO validation, or sensitive payload clearing globally for that command.
- `nl80211_pre_doit()` calls `dev_hold(dev)` before checking whether `dev` is non-NULL in the netdev/wdev path. This relies on `__cfg80211_wdev_from_attrs()` returning a wdev shape compatible with the selected internal flags; flag misuse can make this path fragile.
- MLO validation in `nl80211_pre_doit()` is intentionally generic. Some commands avoid `NL80211_FLAG_MLO_VALID_LINK_ID` because link-id validity depends on command payload semantics; comments call out `SET_KEY`, `DEL_STATION`, and `REMAIN_ON_CHANNEL` as special or questionable cases.
- `NL80211_FLAG_CLEAR_SKB` is a security-sensitive invariant. Key/PMK/auth/connect/vendor payloads that may contain secrets should retain this flag; missing it can leave secret material in freed skb heap memory.
- Notification builders generally drop events silently on allocation or attribute failure. Callers cannot assume userspace was notified unless a helper returns a status and the caller checks it.
- Several emitted messages conditionally omit zero-valued attributes, such as RSSI/signal fields. Userspace must treat absent attributes differently from explicit zero.
- `cfg80211_net_detect_results()` returns success even if it exits early through `out` after nested attribute failure; the caller treats nonzero as failure. This helper depends on nested cancel/end behavior rather than returning the exact encoding failure.
- `cfg80211_report_obss_beacon_khz()` holds `beacon_registrations_lock` while allocating/building/unicasting per registration. It uses `GFP_ATOMIC`, but long receiver lists still lengthen spinlock hold time.
- `cfg80211_del_sta_sinfo()` releases `sinfo` content only when skb allocation fails. If `nl80211_send_station()` fails after allocation, the function frees the skb and returns without locally releasing `sinfo`; ownership expectations are cross-chunk and must be verified with `nl80211_send_station()`/station-info lifetime rules.
- `cfg80211_external_auth_request()` preserves a historical ABI quirk by sending `WLAN_AKM_SUITE_SAE` as big-endian in `NL80211_ATTR_AKM_SUITES`. Normalizing this would break older userspace.
- Stateful notifications such as `cfg80211_links_removed()`, `cfg80211_ch_switch_notify()`, `cfg80211_cqm_rssi_notify()`, and `cfg80211_nan_cluster_joined()` update kernel state before or while notifying. Event loss does not roll back the state change.

## Unresolved Cross-Chunk References

- The chunk begins at line 18683 inside the end of `nl80211_set_ttlm()`; its function signature, local variables, and earlier type/iftype checks are above this range.
- Most `.doit` callbacks referenced in `nl80211_small_ops[]` are defined earlier in `nl80211.c`, including interface, key, station, scan, auth/assoc/connect, NAN command, vendor, TDLS, TID, AP/link, and radar handlers.
- The nl80211 policy table, multicast group table, generic header builder, channel/chandef encoders, station encoder, wiphy/interface encoders, and many parse helpers are earlier in the file.
- `nl80211_process_links()` is called by `nl80211_assoc_ml_reconf()` but defined earlier; its BSS reference ownership and validation semantics determine whether the cleanup loop is sufficient.
- `cfg80211_assoc_ml_reconf()`, `rdev_set_ttlm()`, `rdev_set_epcs()`, `rdev_set_sar_specs()`, and other `rdev_*` wrappers dispatch into cfg80211/driver operations outside this chunk.
- The exported functions in this range are called by cfg80211 core paths and drivers outside `nl80211.c`; the exact call-side locking and lifetime contracts are not visible here.
- CONFIG-dependent coverage is partial: `CONFIG_CFG80211_CRDA_SUPPORT`, `CONFIG_NL80211_TESTMODE`, `CONFIG_PM`, and `CONFIG_CFG80211_REG_RELAX_NO_IR` alter command availability or helper compilation outside this chunk's runtime path.
