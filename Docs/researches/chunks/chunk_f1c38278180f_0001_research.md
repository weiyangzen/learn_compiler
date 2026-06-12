# Chunk Research: chunk_f1c38278180f_0001

Source path: `sources/linux/net/wireless/nl80211.c`
Line range: 1-9100

## Scope

This chunk is the opening 9,100-line slice of the Linux cfg80211/nl80211 generic-netlink implementation. It defines the nl80211 netlink family state used by the rest of the file, the top-level attribute validation policy, dump and reply helpers, and many command handlers for wiphy, interface, key, AP/beacon, and station operations.

The chunk starts at the file license/includes and ends inside `nl80211_new_station()`, at the comment that precedes station-flag invariant handling. The station-add implementation is therefore incomplete in this chunk; the remaining iftype-specific validation and driver call continue in the next chunk.

## APIs And Data Defined

- Netlink family and multicast scaffolding:
  - `static struct genl_family nl80211_fam`
  - `enum nl80211_multicast_groups`
  - `nl80211_mcgrps[]`
  - `nl80211hdr_put()`, exported inside this file as the common generic-netlink header builder
- Device lookup helpers:
  - `__cfg80211_wdev_from_attrs()` resolves `NL80211_ATTR_IFINDEX` and/or `NL80211_ATTR_WDEV` to a `struct wireless_dev`.
  - `__cfg80211_rdev_from_attrs()` resolves `NL80211_ATTR_WIPHY`, `NL80211_ATTR_IFINDEX`, and/or `NL80211_ATTR_WDEV` to a `struct cfg80211_registered_device`.
  - `cfg80211_get_dev_from_info()` is a thin wrapper for command pre-processing.
- Attribute validators:
  - Beacon and IE validation: `validate_beacon_head()`, `validate_ie_attr()`.
  - Capability validation: `validate_he_capa()`, `validate_uhr_capa()`, `validate_uhr_operation()`.
  - Selector and NAN-specific validation: `validate_supported_selectors()`, `validate_nan_cluster_id()`, `validate_nan_avail_blob()`, `validate_nan_ulw()`.
- Netlink policies:
  - The primary `nl80211_policy[NUM_NL80211_ATTR]` table spans command arguments for wiphy, channel, interface, keys, AP/beacon, mesh, scan/connect, MLO, NAN, S1G, UHR, and other feature families.
  - Nested policies visible here include FTM responder, peer measurement/FTM request, HE OBSS PD, HE BSS color, TX rates, TID config, FILS discovery, unsolicited broadcast probe response, SAR, MBSSID config, STA WME, S1G short beacon, NAN config/band/peer-map, keys/default-key flags, WoWLAN, coalesce, rekey, sched-scan match/plan, BSS selection, NAN function/SRF, and packet patterns.
- Dump and message builders:
  - `nl80211_prepare_wdev_dump()` parses dump request attributes once, stores the selected wiphy/wdev identity in `cb->args`, and reacquires it across dump callbacks.
  - `nl80211_msg_put_channel()`, `nl80211_msg_put_wmm_rules()`, `nl80211_put_txq_stats()`, `nl80211_put_iftypes()`, `nl80211_put_iface_combinations()`, and related helpers serialize kernel capability/state structures into nl80211 attributes.
  - `nl80211_send_wiphy()`, `nl80211_dump_wiphy()`, `nl80211_get_wiphy()`, `nl80211_send_iface()`, `nl80211_dump_interface()`, and `nl80211_get_interface()` implement the major query/dump APIs in this range.
- Wiphy and channel commands:
  - `nl80211_parse_chandef()` and `_nl80211_parse_chandef()` parse user channel definitions, including frequency offset, width, EDMG, S1G, and puncturing.
  - `__nl80211_set_channel()`, `nl80211_set_channel()`, `nl80211_set_wiphy_radio()`, and `nl80211_set_wiphy()` apply channel, TXQ, TX power, antenna, retry, fragmentation, RTS, coverage, dynamic ACK, and TXQ global parameters.
  - `nl80211_send_chandef()` is exported and serializes `struct cfg80211_chan_def`.
- Interface commands:
  - `parse_monitor_flags()`, `nl80211_parse_mon_options()`, `nl80211_valid_4addr()`, and `nl80211_parse_vif_radio_mask()` validate interface creation/change options.
  - `nl80211_set_interface()`, `_nl80211_new_interface()`, `nl80211_new_interface()`, and `nl80211_del_interface()` implement interface mutation, creation, and deletion.
  - `nl80211_set_noack_map()` forwards per-interface no-ACK bitmap updates.
- Key commands:
  - `struct key_parse` and `nl80211_parse_key_new()`, `nl80211_parse_key_old()`, `nl80211_parse_key()`, and `nl80211_parse_connkeys()` handle legacy and nested key attribute forms.
  - `nl80211_key_allowed()` gates key operations by interface type and connection/security state.
  - `nl80211_validate_key_link_id()` enforces MLO group-key link rules.
  - `nl80211_get_key()`, `nl80211_set_key()`, `nl80211_new_key()`, and `nl80211_del_key()` implement key query, default selection, insertion, and deletion.
- AP/beacon commands:
  - Beacon parsing helpers: `nl80211_parse_beacon()`, `nl80211_parse_mbssid_config()`, `nl80211_parse_mbssid_elems()`, `nl80211_parse_rnr_elems()`, `nl80211_parse_he_bss_color()`, `nl80211_parse_he_obss_pd()`, `nl80211_parse_fils_discovery()`, `nl80211_parse_unsol_bcast_probe_resp()`, and `nl80211_parse_s1g_short_beacon()`.
  - AP parameter derivation and validation: `nl80211_calculate_ap_params()`, `nl80211_get_ap_channel()`, `nl80211_valid_auth_type()`, and `nl80211_validate_ap_phy_operation()`.
  - Command handlers: `nl80211_start_ap()`, `nl80211_set_beacon()`, and `nl80211_stop_ap()`.
  - `nl80211_send_ap_started()` emits an MLME multicast notification on successful AP start.
- Station query/change/add support:
  - `parse_station_flags()`, `nl80211_put_sta_rate()`, `nl80211_put_signal()`, `nl80211_fill_link_station()`, `nl80211_send_station()`, `cfg80211_sta_set_mld_sinfo()`, `nl80211_dump_station()`, and `nl80211_get_station()` serialize station data and aggregate MLO link statistics.
  - `cfg80211_check_station_change()` is exported and validates station-parameter changes by station type.
  - `get_vlan()`, `nl80211_parse_sta_wme()`, `nl80211_parse_sta_channel_info()`, `nl80211_set_station_tdls()`, `nl80211_parse_sta_txpower_setting()`, `nl80211_set_station()`, and the first part of `nl80211_new_station()` parse and validate station mutation/addition inputs.

## Control Flow

Generic-netlink commands enter this file through operation tables outside this chunk. For handlers in this range, the common flow is:

1. Command pre-processing resolves `rdev`, `wdev`, and/or `net_device` from validated nl80211 attributes and places them in `info->user_ptr`.
2. The handler checks operation support in `rdev->ops` and interface type, validates required attributes, and parses nested policies.
3. It builds cfg80211-domain parameter structs using pointers into netlink attribute payloads for immutable request data and heap allocation for variable arrays such as ACL, MBSSID, RNR, AP settings, and station link info.
4. It calls the relevant `rdev_*` driver operation or cfg80211 helper.
5. It updates cfg80211-visible cached state only after successful driver/cfg80211 calls, then sends replies or multicast notifications as needed.

The wiphy dump path is stateful and split-aware. `nl80211_dump_wiphy()` allocates `struct nl80211_dump_wiphy_state` in `cb->args[0]`, parses filters once, iterates registered devices under RTNL, locks each wiphy, and repeatedly calls `nl80211_send_wiphy()`. `nl80211_send_wiphy()` advances `split_start`, `band_start`, `chan_start`, and `capa_start` so large capability dumps can be continued across netlink dump callbacks without duplicating already-sent sections. On unsplit oversized dumps it can request a larger dump allocation and retry.

The interface dump path reuses `nl80211_dump_wiphy_parse()` for filtering, then walks `rdev->wiphy.wdev_list` and calls `nl80211_send_iface()` for each visible wireless device. MLO-capable interfaces include nested per-link MAC/channel/TX-power attributes.

Channel parsing has a strict validation pipeline: require a control frequency, derive an initial chandef, optionally apply legacy channel type or explicit channel width/center frequencies, parse EDMG and puncturing, validate with cfg80211 chandef helpers, check channel usability/regulatory flags, and reject unsupported 5/10 MHz widths. Setting AP/GO channels either stores a preset chandef or, for a running AP with driver support, performs dynamic AP channel-width change with same-primary-channel restrictions.

Key handling supports two user ABI forms. `nl80211_parse_key()` normalizes nested and legacy attributes into `struct key_parse`, rejects conflicting default flags and out-of-range default key indexes, and command handlers then enforce interface state, key type, MLO link rules, cipher validation, and driver operation availability.

AP start is the densest flow in this chunk. `nl80211_start_ap()` requires beacon interval, DTIM period, and beacon head; parses beacon data and optional AP features; derives auth/crypto/channel/beacon-rate/MBSSID/S1G/FILS/unsolicited-probe-response/UHR state; performs regulatory beacon checks and PHY-operation checks; calls `rdev_start_ap()`; then caches AP beacon interval, chandef, SSID, connection owner, and multicasts `NL80211_CMD_START_AP`.

Station query flow allocates per-link station-info storage before driver calls, lets the driver fill `struct station_info`, optionally aggregates MLO link statistics via `cfg80211_sta_set_mld_sinfo()`, and serializes the result into nested `NL80211_ATTR_STA_INFO` attributes. `nl80211_send_station()` always releases station-info dynamic content before returning.

`nl80211_new_station()` is only partially visible. Up to line 9100 it validates required MAC/rate/AID/listen attributes depending on NAN vs non-NAN, parses MLD vs link MAC addressing, station capabilities, HE/EHT/UHR dependencies, EML, HE 6 GHz, S1G, opmode, plink action, airtime, per-STA TX power, supported channel info, WME, station flags, and rejects advanced PHY capabilities without WME. The iftype-specific validation and the final add-station operation are outside this requested range.

## State And Data Effects

- Global/file-local state:
  - `nl80211_fam` and `nl80211_mcgrps[]` describe the generic-netlink family and multicast groups used throughout the file.
  - `nl80211_policy[]` and nested policy tables define the user ABI accepted by the handlers.
- Netlink dump state:
  - `netlink_callback.args` stores dump cursor data for wiphy, interface, and station dumps.
  - `nl80211_dump_wiphy_state` tracks split dump positions and optional wiphy filter.
- Wiphy state:
  - `nl80211_set_wiphy()` may mutate `rdev->wiphy` retry limits, fragmentation threshold, RTS threshold, per-radio RTS threshold, coverage class, TXQ limit/memory/quantum, antenna settings, and TX power.
  - Changes that require driver confirmation snapshot old values and roll back cached wiphy fields if `rdev_set_wiphy_params()` fails.
- Wireless-device/interface state:
  - Interface creation registers or initializes new `wireless_dev` objects, stores owner netlink port when requested, sets mesh IDs, and can assign radio masks.
  - Interface changes can update type, monitor parameters, 4-address mode, mesh ID, and radio mask.
  - Deletion closes netdevs, clears `info->user_ptr[1]` for netdev-less wdevs, closes dependents, and removes the virtual interface.
- Key/security state:
  - Key commands affect driver key tables via `rdev_add_key()`, `rdev_del_key()`, `rdev_set_default_key()`, `rdev_set_default_mgmt_key()`, and `rdev_set_default_beacon_key()`.
  - With `CONFIG_CFG80211_WEXT`, successful default-key operations update `wdev->wext.default_key` or `default_mgmt_key`.
  - Connection WEP keys parsed by `nl80211_parse_connkeys()` are copied into `cfg80211_cached_keys` and may force `no_ht`.
- AP state:
  - Successful `nl80211_start_ap()` updates `wdev->links[link_id].ap.beacon_interval`, `wdev->links[link_id].ap.chandef`, `wdev->u.ap.ssid`, and optionally `wdev->conn_owner_nlportid`.
  - `nl80211_set_beacon()` does not directly cache the new beacon; it validates and forwards a `cfg80211_ap_update` to the driver.
  - AP start emits MLME multicast state to nl80211 listeners.
- Station state:
  - `nl80211_set_station()` does not directly mutate station tables; it builds `station_parameters`, validates local constraints, obtains a VLAN reference if needed, and delegates to `rdev_change_station()`.
  - Station dump/get paths only read driver-provided station state and aggregate/serialize it.
  - The visible part of `nl80211_new_station()` builds `station_parameters`; actual station insertion is beyond line 9100.

## Dependencies

- Kernel networking/netlink infrastructure: `<net/genetlink.h>`, `<linux/netlink.h>`, `struct sk_buff`, `struct genl_info`, `struct netlink_callback`, net namespaces, RTNL, netdevice lookup/reference helpers, and netlink attribute parsing/serialization APIs.
- cfg80211 core types and helpers from `<net/cfg80211.h>`, `"core.h"`, `"nl80211.h"`, `"reg.h"`, and `"rdev-ops.h"`.
- Driver operation wrappers in `rdev-ops.h`, including wiphy, interface, AP, key, station, TXQ, channel, antenna, power, and monitor/channel operations.
- IEEE 802.11 helpers and constants from `<linux/ieee80211.h>` and cfg80211/mac80211 utility helpers, including element walking, capability-size checks, chandef validation, supported-band capability lookup, bitrate calculation, and regulatory checks.
- Build configuration gates:
  - `CONFIG_PM` controls WoWLAN policy and capability serialization in this chunk.
  - `CONFIG_NL80211_TESTMODE` exposes testmode multicast/command advertisement pieces.
  - `CONFIG_CFG80211_WEXT` preserves legacy wireless-extension default-key state.
- Later chunks define command operation tables, pre/post-doit locking and object lookup, many command handlers referenced as supported commands, and notification functions such as `nl80211_notify_iface()`.

## Risks And Invariants

- Attribute policy correctness is security-critical. Most handlers trust `info->attrs` to match `nl80211_policy[]` and nested policies before using `nla_data()` pointers and lengths. Missing length/type constraints can become parser confusion or out-of-bounds reads in downstream helpers.
- Device lookup is namespace-sensitive. `__cfg80211_rdev_from_attrs()` and dump helpers must reject cross-netns devices, and `nl80211_prepare_wdev_dump()` explicitly re-checks the wiphy namespace across dump callbacks because `SET_WIPHY_NETNS` can move a wiphy.
- Locking order is delicate. The chunk alternates RTNL and wiphy mutex locking, temporarily drops the wiphy mutex around interface deletion, and relies on command pre/post processing outside this chunk. Changing lock order can deadlock with netdev notifiers or device removal.
- Netlink dump cursors use raw `cb->args` slots for pointers and integer state. Cursor layout must stay matched between prepare/dump/done functions, and pointer storage in `long` assumes the kernel callback ABI.
- Split wiphy dump state is an ABI compatibility mechanism. Adding large attributes to unsplit sections can break older userspace or force `-EMSGSIZE`; new capability data should be split-aware.
- Many request structs contain pointers directly into the netlink skb. They are only valid during the handler call; drivers must not retain those pointers beyond the operation unless the cfg80211 contract explicitly copies them.
- Error unwinding around nested allocations and device references matters. AP start frees ACL, MBSSID, RNR, AP settings, and extra TX netdev references; station paths release `station_info` content; VLAN references are put after `rdev_change_station()`.
- MLO link ID rules are uneven by object type. Pairwise keys reject link IDs, group keys require link IDs on MLO devices, AP/channel/beacon/station paths use `nl80211_link_id()` defaults, and some FIXME coverage remains for AP MLO capability validation.
- Rate-mask parsing must preserve "non-empty" invariants. Empty legacy rates are allowed only when HT/VHT/HE/EHT masks provide usable rates; beacon TX rate validation requires exactly one selected rate across all legacy/MCS families.
- AP beacon parsing spans multiple 802.11 feature generations. HE/EHT/UHR/S1G/MBSSID/FILS validation depends on consistent IE lengths and feature flags; accepting incompatible combinations can expose driver/firmware assumptions.
- `cfg80211_sta_set_mld_sinfo()` aggregates per-link counters and signal/rate choices into MLD-level station info. Incorrect filled-bit manipulation can report misleading stats or serialize uninitialized fields.
- The chunk ends mid-function. Any audit of `nl80211_new_station()` must include the continuation before drawing conclusions about full station-add validation or side effects.

## Unresolved Cross-Chunk References

- `nl80211_new_station()` continues after line 9100. The remaining switch over `wdev->iftype`, final validation, VLAN handling, `rdev_add_station()` call, and cleanup are outside this chunk.
- The delete-station, mesh path, regulatory, mesh config, scan, authentication/association/connect, management-frame, WoWLAN/coalesce setters, NAN, vendor, QoS/TID, MLO link, operation tables, pre/post-doit, SAR setters, notification helpers, and init/exit logic all live later in `nl80211.c`.
- `nl80211_crypto_settings()` is forward-declared at the top and used by `nl80211_start_ap()` here, but its implementation is outside this chunk.
- `nl80211_notify_iface()` is called by `nl80211_set_interface()` and defined later.
- Generic-netlink operation registration and flags that determine which handlers receive `rdev`, `wdev`, `netdev`, RTNL, and wiphy locks are not visible in this range.
- The exact contracts for all `rdev_*` operations are in cfg80211 headers and driver implementations outside this chunk.
- Some helper semantics are external to this file, including regulatory beacon checks, chandef usability, MLO link iteration macros, cfg80211 station-info cleanup, and IEEE capability-size validators.
