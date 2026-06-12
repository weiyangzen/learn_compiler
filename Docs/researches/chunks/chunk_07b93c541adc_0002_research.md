# Chunk Research: chunk_07b93c541adc_0002

Source: `sources/linux/net/wireless/nl80211.c`
Line range: 9101-18682

## Scope Notes

This chunk starts in the tail of `nl80211_new_station()` and ends inside the first validation branch of `nl80211_set_ttlm()`. It therefore contains complete handlers for many nl80211 commands plus partial boundary code for station creation at the start and TTLM configuration at the end.

## APIs and Entry Points

The chunk implements nl80211 generic-netlink command handlers and helper APIs for these areas:

- Station deletion and MLO link-station management: `nl80211_del_station()`, `nl80211_add_link_station()`, `nl80211_modify_link_station()`, `nl80211_remove_link_station()`, and shared `nl80211_add_mod_link_station()`.
- Mesh path, proxy path, and mesh configuration: `nl80211_send_mpath()`, dump/get/set/new/del mpath handlers, MPP get/dump handlers, mesh config get/parse/update, and mesh join/leave.
- BSS and regulatory operations: `nl80211_set_bss()`, `nl80211_req_set_reg()`, `nl80211_reload_regdb()`, regulatory domain dump/reply helpers, and CRDA-backed `nl80211_set_reg()` when configured.
- Scan, scheduled scan, DFS, channel switch, BSS scan-result dump, and survey dump: `nl80211_trigger_scan()`, `nl80211_abort_scan()`, scheduled-scan parser/start/stop, radar detection/notification, CSA parsing, `nl80211_channel_switch()`, `nl80211_dump_scan()`, and `nl80211_dump_survey()`.
- MLME station-client workflows: authenticate, associate, deauthenticate, disassociate, connect/update-connect/disconnect, IBSS join/leave, remain-on-channel, management-frame registration/transmit/cancel, power save, CQM, PMKSA, TDLS, and control-port TX.
- Testmode and vendor command plumbing: event/reply skb allocation, testmode do/dump under `CONFIG_NL80211_TESTMODE`, vendor command policy checking, do/dump dispatch, reply helpers, and sender lookup.
- Power management packet filters: WoWLAN get/set and parsers under `CONFIG_PM`, packet coalescing get/set/free/parsing, and rekey data installation.
- NAN and P2P device operations: P2P start/stop; NAN start/stop, configuration parsing, function add/delete/change, match/termination/schedule notifications, local and peer schedule parsing/validation.
- Later feature handlers: QoS map, WMM admission TS add/delete, TDLS channel switch/cancel, multicast-to-unicast, PMK set/delete, external auth response, FTM responder stats, OWE update, mesh-link probing, TID config, AP color change, FILS AAD, AP MLO link add/remove, hardware timestamp settings.

Externally visible/exported APIs in this chunk include:

- `nl80211_parse_random_mac()`
- `__cfg80211_alloc_event_skb()`
- `__cfg80211_send_event_skb()`
- `cfg80211_free_coalesce()`
- `cfg80211_nan_match()`
- `cfg80211_nan_func_terminated()`
- `cfg80211_nan_sched_update_done()`
- `__cfg80211_alloc_reply_skb()`
- `cfg80211_vendor_cmd_reply()`
- `cfg80211_vendor_cmd_get_sender()`

## Control Flow

Most handlers follow a common nl80211 pattern:

1. Pull `struct cfg80211_registered_device *rdev`, `struct wireless_dev *wdev`, or `struct net_device *dev` from `info->user_ptr`.
2. Validate required netlink attributes and interface type.
3. Check wiphy feature flags, extended feature bits, operation callbacks, and current connection/running state.
4. Parse nested attributes into cfg80211 request structs.
5. Call a cfg80211/rdev operation.
6. For query or cookie-producing commands, allocate an skb, build an nl80211 reply, and send it with `genlmsg_reply()`.

Station handling at the start finishes `nl80211_new_station()`. It gates AP, mesh, station/TDLS, NAN, and NAN-data behavior differently, rewrites compatibility station flags for older AP userspace, validates link IDs against `wdev->valid_links`, sets `params.epp_peer`, calls `rdev_add_station()`, and drops a referenced VLAN device on exit. `nl80211_del_station()` validates interface types, deletion subtype/reason code, optional MLO link ID semantics, and calls `rdev_del_station()`.

Mesh path and MPP flow uses dump cursors in `cb->args[2]`, repeatedly calls driver dump operations until `-ENOENT`, and emits one netlink message per path via `nl80211_send_mpath()`. Get/set/new/delete paths require mesh point interfaces and corresponding rdev ops.

Mesh config parsing uses nested policies and a bitmask where each mesh config attr maps to `BIT(attr - 1)`. Some values are validated by policy, while path timeout/refresh values and HT operation mode receive additional semantic checks. Mesh join starts from `default_mesh_config` and `default_mesh_setup`, applies optional mesh config/setup, validates beacon/DTIM/rates/DFS/control-port attributes, and enters cfg80211 via `__cfg80211_join_mesh()`.

Regulatory flow supports both user hints and domain dumps. `nl80211_req_set_reg()` handles user/cell-base alpha2 hints and indoor hints, while `nl80211_get_reg_do()` and `nl80211_get_reg_dump()` report global and per-wiphy regulatory domains under RCU and RTNL protection. The CRDA path parses nested regulatory rules into a flex-array `ieee80211_regdomain` and transfers ownership to `set_regdom()`.

Scan flow validates frequency lists for duplicates, allocates a variable-sized `cfg80211_scan_request_int`, fills channels/SSIDs/IE/rates/duration/flags, handles random-MAC parsing and legacy BSSID-via-MAC compatibility, stores `rdev->scan_req`, and calls `cfg80211_scan()`. Scheduled scan parsing builds one allocation containing channels, SSIDs, matchsets, scan plans, and optional IE, including legacy RSSI-only matchset behavior. Start/stop scheduled scan supports multi-request cookies and owner nlportid restrictions.

DFS and channel-switch flow relies on chandef parsing and regulatory checks. Radar detection validates DFS region and chandef DFS requirements, rejects already beaconing links except for allowed MLO cases, marks CAC state, and records CAC timing on the current link. Channel switch validates interface state, AP beacon replacement and CSA countdown offsets, DFS handling flags, optional unsolicited broadcast probe response, and then calls `rdev_channel_switch()`.

BSS scan-result dumping walks `rdev->bss_list` under `bss_lock`, expires BSS entries only on the first dump call, tracks consistency with `rdev->bss_generation`, filters non-normal BSS entries unless requested, and serializes BSS/IE/status/use/cannot-use data. Survey dump similarly iterates driver survey indices and can include radio stats only when requested.

Authentication and association are split between explicit MLME (`nl80211_authenticate()`, `nl80211_associate()`) and connect (`nl80211_connect()`). The association path includes MLO-specific parsing with `NL80211_ATTR_MLO_LINKS`, per-link BSS lookup, rejection of per-link elements on the association link, and per-link error reporting via `extack`. `nl80211_crypto_settings()` is shared by associate and connect and validates control-port, cipher, AKM, PMK, SAE password, and SAE PWE attributes.

Connection ownership is enforced by `conn_owner_nlportid` in association, deauth, disassoc, connect, disconnect, IBSS, and mesh paths. Commands using `NL80211_ATTR_SOCKET_OWNER` store the sender and sometimes a disconnect BSSID for later permission checks.

Management-frame flow lets userspace register frame matches, transmit management frames with optional off-channel and CSA offset handling, and cancel waits by cookie. It allows NAN/NAN-data only when secure NAN or userspace discovery-engine support is advertised.

WoWLAN and coalesce parsing build owned kernel-side copies of pattern masks/payloads, TCP wake parameters, and net-detect scheduled-scan configs. Error paths free partially built allocations and release TCP sockets where needed.

NAN flow parses supported bands, default and explicit channels, band configs, cluster IDs, vendor/extra attrs, and discovery timing. NAN function add allocates a `cfg80211_nan_func`, validates function type-specific attributes, optional SRF and match filters, calls `rdev_add_nan_func()`, and replies with cookie and instance ID. NAN schedule commands parse repeated `NL80211_ATTR_NAN_CHANNEL` attributes from the raw netlink header rather than only `info->attrs`, then validate schedules, channel compatibility, map IDs, and single-radio time-slot conflicts.

Vendor and testmode flows temporarily set `rdev->cur_cmd_info` so driver/vendor code can allocate replies through exported helpers. Vendor commands enforce declared policy shape (`VENDOR_CMD_RAW_DATA` versus nested policy), optional wdev/netdev/running requirements, and callback availability.

Late MLO link handlers add/remove AP links and add/modify/remove per-link stations. `nl80211_add_link()` mutates `wdev->valid_links` and link address before calling `rdev_add_intf_link()`, then rolls those fields back on failure. Link-station add/modify validates MLD/link MACs, link ID, rates, HE/EHT/UHR dependency ordering, 6 GHz capability, opmode notification, and TX power before calling the relevant rdev operation.

## State and Data Ownership

Important state touched in this chunk:

- `rdev->scan_req`, `rdev->scan_msg`, `rdev->sched_scan_req_list`, and scheduled-scan request cookies.
- `rdev->bss_list`, `rdev->bss_generation`, and scan-result BSS lifetimes.
- `rdev->wiphy.wowlan_config`, `rdev->coalesce`, and their dynamically allocated nested patterns/configs.
- `rdev->cur_cmd_info`, used only around testmode/vendor callbacks and reply helpers.
- `rdev->crit_proto_nlportid`, `rdev->radar_chandef`, DFS work items, and CAC state in `wdev->links[link_id]`.
- `wdev->conn_owner_nlportid`, `wdev->disconnect_bssid`, `wdev->connected`, `wdev->ps`, `wdev->cqm_config`, `wdev->unexpected_nlportid`, `wdev->is_running`, and MLO `wdev->valid_links`.
- NAN runtime state in `wdev->u.nan`, including schedule-update pending flag, local channels, owner nlportid routing, and driver-owned NAN function instances.

Memory ownership patterns are explicit but varied:

- Request structs are usually allocated with `kzalloc()`, `kzalloc_flex()`, `kzalloc_objs()`, or variable-size pointer arithmetic and freed on local error paths.
- BSS references acquired by cfg80211 lookup are released with `cfg80211_put_bss()` over all association links.
- Coalesce and WoWLAN configs own copied packet-pattern memory; helper frees release each nested mask allocation.
- TCP WoWLAN config may own a kernel socket and must release it on parse failure or replacement.
- Reply/event skbs store `rdev`, header, and nested-data pointers in `skb->cb` until finalization; send/reply helpers clear `skb->cb` before handing the skb to netlink.
- NAN function filter entries use `nla_memdup()` per filter and are released through `cfg80211_free_nan_func()` on failure.

Locking and lifetime constraints visible in this chunk:

- Dump paths commonly rely on `nl80211_prepare_wdev_dump()` acquiring `wiphy.mtx`, then call `wiphy_unlock()` before returning.
- Regulatory get paths combine RTNL and RCU locks; regulatory dump iterates `cfg80211_rdev_list` under RCU.
- BSS dump uses `spin_lock_bh(&rdev->bss_lock)` while walking scan results.
- NAN/P2P stop/start and some DFS paths use wiphy guard/unlock helpers.
- Some code comments explicitly accept a race, e.g. management TX link validation cannot fully validate the target station after unlock and leaves that to the driver.

## Dependencies

This chunk depends on earlier local helpers and policies in the same file, including:

- Netlink message construction and parsing: `nl80211hdr_put()`, `nl80211_policy`, `nl80211_link_id()`, `nl80211_link_id_or_invalid()`, key parsing, beacon parsing, chandef parsing, bitrate-mask parsing, rate/status serialization helpers, NAN/testmode/vendor policies.
- Interface and wiphy lookup helpers: `nl80211_prepare_wdev_dump()`, `__cfg80211_wdev_from_attrs()`, `__cfg80211_rdev_from_attrs()`, `cfg80211_get_dev_from_info()`.
- Capability and validation helpers: `nl80211_valid_auth_type()`, `validate_ie_attr()`, `validate_acl_mac_addrs()`, `validate_beacon_tx_rate()`, `nl80211_parse_unsol_bcast_probe_resp()`, `nl80211_parse_sta_txpower_setting()`.

It also depends heavily on cfg80211 and driver-operation wrappers:

- Driver wrappers such as `rdev_add_station()`, `rdev_del_station()`, `rdev_dump_mpath()`, `rdev_change_bss()`, `rdev_sched_scan_start()`, `rdev_channel_switch()`, `rdev_add_nan_func()`, `rdev_set_tid_config()`, `rdev_set_hw_timestamp()`, and many others.
- cfg80211 core helpers such as `cfg80211_scan()`, `cfg80211_connect()`, `cfg80211_disconnect()`, `cfg80211_mlme_auth()`, `cfg80211_mlme_assoc()`, `cfg80211_mlme_mgmt_tx()`, `cfg80211_join_ocb()`, `__cfg80211_join_mesh()`, `cfg80211_nan_set_local_schedule()`.
- Regulatory/channel helpers such as `cfg80211_reg_can_beacon()`, `cfg80211_reg_can_beacon_relax()`, `cfg80211_chandef_dfs_required()`, `cfg80211_chandef_dfs_usable()`, `cfg80211_chandef_compatible()`, `cfg80211_wdev_channel_allowed()`, and `regulatory_hint_*()`.
- Kernel subsystems: generic netlink, netlink attribute APIs, RCU, RTNL, spinlocks, rfkill, sockets/INET for WoWLAN TCP, workqueues, and exported symbol mechanics.

## Risks and Edge Cases

- The chunk starts mid-function, so local variables and earlier station-add validation are not visible here. Changes to the hidden portion can alter assumptions about `params`, `mac_addr`, `auth_assoc`, and VLAN reference ownership.
- Many handlers pass pointers directly into netlink attribute memory to driver/cfg80211 calls. Those callees must consume synchronously or copy data before the netlink message lifetime ends.
- Variable-sized allocations rely on `struct_size()`, `array_size()`, and `size_add()`. These helpers reduce overflow risk, but pointer layout in scheduled scan and scan request parsing is dense and easy to break.
- Scheduled scan preserves legacy semantics where RSSI-only matchsets may become a default RSSI threshold rather than standalone matches. Simplifying this behavior would regress older userspace.
- Several feature gates are subtle combinations of wiphy flags, ext features, op callback presence, interface type, and current connection/beaconing state. Missing any gate could expose unsupported driver operations.
- MLO handling is distributed across association, scan status, station, management TX, AP links, and hardware timestamp paths. Some code validates link IDs against `wdev->valid_links`; other paths intentionally leave station-link validation to drivers.
- `nl80211_add_link()` mutates `wdev->valid_links` before invoking the driver and rolls back only on immediate failure. Later driver/core assumptions must treat that mutation order carefully.
- DFS/radar/channel-switch paths must keep regulatory state, CAC state, AP beacon state, and background-radar behavior consistent. Incorrect DFS flag handling can either reject valid channel moves or allow unsafe ones.
- WoWLAN TCP parsing opens a socket and may allocate a port. Error paths release the socket locally, but ownership transfers into `wiphy.wowlan_config` after successful installation.
- Coalesce rule parsing allocates nested pattern arrays incrementally. The centralized free helper expects `n_patterns` and partially initialized masks to be coherent on all error paths.
- NAN schedule parsing uses `nlmsg_for_each_attr_type()` over the original netlink header to support repeated top-level `NL80211_ATTR_NAN_CHANNEL` attributes. Replacing this with `info->attrs` would lose repeated attributes.
- NAN map validation rejects compatible channels across peer maps and same-slot overlap only on single-radio devices. This depends on accurate `wiphy->n_radio`.
- Vendor/testmode reply helpers depend on `rdev->cur_cmd_info` being set only during callback execution. Reentrant or asynchronous driver usage of reply helpers would hit WARN paths or reply to stale context.
- `nl80211_vendor_cmd_dump()` treats `dumpit()` return values specially: positive means a completed message, `-ENOBUFS`/`-ENOENT` ends the current skb, and `<= 0` exits. Driver callbacks must follow that contract.
- Connection-owner enforcement depends on userspace setting `NL80211_ATTR_SOCKET_OWNER`; commands without ownership remain broadly available unless other state rejects them.
- Some handlers return success for no-op states, such as stopping absent critical protocol or setting power-save to the existing value, which is part of observable userspace behavior.

## Unresolved Cross-Chunk References

- The beginning of `nl80211_new_station()` before line 9101 is outside this chunk. It defines and populates `params`, `mac_addr`, `auth_assoc`, station flags, VLAN handling prerequisites, and initial validation.
- `nl80211_set_ttlm()` continues after line 18682. This chunk only shows its declarations and the first station/P2P-client iftype check, not the attribute parsing or driver call.
- Generic-netlink operation tables mapping commands to these handlers are outside this line range, so exact command registration, pre/post hooks, and permission flags must be resolved in another chunk.
- Definitions of nl80211 policies used here, including many NAN, WoWLAN, coalesce, CQM, vendor, and TID policies, are partly outside this chunk.
- Event-sending functions after this chunk likely consume state established here, especially scan, MLME, NAN, CQM, radar, and MLO link events.
- Driver wrapper implementations and cfg80211 core behavior are outside this file range; this report only covers how nl80211 validates and dispatches into them.
