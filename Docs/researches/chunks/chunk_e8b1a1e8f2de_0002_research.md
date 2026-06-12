# Chunk Research: chunk_e8b1a1e8f2de_0002

Source path: `sources/linux/include/net/cfg80211.h`  
Line range: 7166-10751

## Scope

This chunk is the driver-facing tail of `cfg80211.h`. It exports channel/frequency helpers, radiotap iterator state, 802.11-to-802.3 data path helpers, information-element parsers, regulatory APIs, scan/BSS lifecycle APIs, MLME and association notifications, vendor/testmode netlink helpers, station/control-port/management-frame events, DFS/radar/channel-switch notifications, interface-combination helpers, NAN/PMSR/external-auth notifications, logging macros, debugfs locked I/O helpers, S1G helpers, and the closing include guard.

Most content is API documentation and prototypes implemented elsewhere in the Linux wireless stack. The executable logic in this chunk is limited to small `static inline` adapters that convert MHz/KHz units, wrap extended parameter structs, initialize local stack parameter objects, set bit flags, perform basic pointer/null checks, or dispatch to lower-level exported functions.

## APIs And Data Structures

- Channel/frequency conversion and validation:
  - `ieee80211_channel_to_khz()`, `ieee80211_channel_to_freq_khz()`, `ieee80211_channel_to_frequency()`, `ieee80211_freq_khz_to_channel()`, `ieee80211_frequency_to_channel()`, `ieee80211_get_channel_khz()`, and `ieee80211_get_channel()` convert among channel numbers, MHz/KHz center frequencies, and `struct ieee80211_channel`.
  - `cfg80211_channel_is_psc()` identifies 6 GHz preferred scanning channels.
  - `ieee80211_radio_freq_range_valid()`, `cfg80211_radio_chandef_valid()`, and `cfg80211_wdev_channel_allowed()` check radio/wdev channel eligibility.
  - `ieee80211_chandef_to_khz()`, S1G start/end helpers, and `cfg80211_s1g_get_primary_sibling()` provide later channel-definition arithmetic.

- Rate and radiotap helpers:
  - `ieee80211_get_response_rate()` and `ieee80211_mandatory_rates()` expose rate table policy.
  - `struct radiotap_align_size`, `struct ieee80211_radiotap_namespace`, `struct ieee80211_radiotap_vendor_namespaces`, and `struct ieee80211_radiotap_iterator` define parser metadata and iteration state.
  - `ieee80211_radiotap_iterator_init()` and `ieee80211_radiotap_iterator_next()` are the public parser entry points.

- 802.11 frame/data-path helpers:
  - `ieee80211_get_hdrlen_from_skb()`, `ieee80211_hdrlen()`, and `ieee80211_get_mesh_hdrlen()` calculate header lengths.
  - `ieee80211_data_to_8023_exthdr()`, `ieee80211_data_to_8023()`, `ieee80211_is_valid_amsdu()`, `ieee80211_amsdu_to_8023s()`, `ieee80211_get_8023_tunnel_proto()`, and `ieee80211_strip_8023_mesh_hdr()` support host-side 802.11/802.3 conversion and A-MSDU decoding.
  - `cfg80211_classify8021d()` classifies data frames for QoS.

- Information-element and neighbor-report helpers:
  - `cfg80211_find_elem_match()` is the core typed IE search API returning `struct element *`.
  - `cfg80211_find_ie_match()` adapts byte-pointer matching by translating IE offsets to element-data offsets and warns on invalid offset conventions.
  - `cfg80211_find_elem()`, `cfg80211_find_ie()`, `cfg80211_find_ext_elem()`, `cfg80211_find_ext_ie()`, `cfg80211_find_vendor_elem()`, and `cfg80211_find_vendor_ie()` are convenience wrappers.
  - `enum cfg80211_rnr_iter_ret` and `cfg80211_iter_rnr()` define reduced-neighbor-report iteration with continue, break, and error results.
  - `cfg80211_defragment_element()`, `cfg80211_get_p2p_attr()`, `ieee80211_ie_split_ric()`, `ieee80211_ie_split()`, and `ieee80211_fragment_element()` handle fragmented, ordered, or vendor-attribute IE data.

- Regulatory APIs:
  - `regulatory_hint()`, `regulatory_set_wiphy_regd()`, `regulatory_set_wiphy_regd_sync()`, `wiphy_apply_custom_regulatory()`, `freq_reg_info()`, `reg_initiator_name()`, `regulatory_pre_cac_allowed()`, and `reg_query_regdb_wmm()` expose regulatory domain setting/query behavior.
  - Beaconing checks are exported through `struct cfg80211_beaconing_check_config`, `cfg80211_reg_check_beaconing()`, `cfg80211_reg_can_beacon()`, and `cfg80211_reg_can_beacon_relax()`.
  - `cfg80211_schedule_channels_check()` schedules later regulatory revalidation when concurrent-operation relaxations may have changed.

- Scan and BSS APIs:
  - `cfg80211_scan_done()`, `cfg80211_sched_scan_results()`, `cfg80211_sched_scan_stopped()`, and `_locked()` notify scan completion/results/stops.
  - `cfg80211_inform_bss_frame_data()`, `cfg80211_inform_bss_frame()`, `cfg80211_inform_bss_data()`, and `cfg80211_inform_bss()` add or update scan BSS records and return references that must be released with `cfg80211_put_bss()`.
  - `cfg80211_gen_new_bssid()`, `cfg80211_is_element_inherited()`, `cfg80211_merge_profile()`, `enum cfg80211_bss_frame_type`, `cfg80211_get_ies_channel_number()`, and `cfg80211_ssid_eq()` support MBSSID/profile/channel/SSID processing.
  - `__cfg80211_get_bss()`, `cfg80211_get_bss()`, `cfg80211_get_ibss()`, `cfg80211_ref_bss()`, `cfg80211_put_bss()`, `cfg80211_unlink_bss()`, `cfg80211_bss_iter()`, and `cfg80211_bss_flush()` expose BSS lookup, refcounting, removal, iteration, and flushing.

- MLME, association, roaming, and connection notification APIs:
  - `cfg80211_rx_mlme_mgmt()`, `cfg80211_auth_timeout()`, `cfg80211_rx_assoc_resp()`, `cfg80211_assoc_failure()`, `cfg80211_tx_mlme_mgmt()`, `cfg80211_rx_unprot_mlme_mgmt()`, `cfg80211_michael_mic_failure()`, `cfg80211_ibss_joined()`, and `cfg80211_notify_new_peer_candidate()` notify cfg80211 about processed MLME events.
  - `struct cfg80211_rx_assoc_resp_data`, `struct cfg80211_assoc_failure`, `struct cfg80211_fils_resp_params`, `struct cfg80211_connect_resp_params`, and `struct cfg80211_roam_info` carry MLO, FILS, BSS, and IE state.
  - `cfg80211_connect_done()` is the structured connection result sink; `cfg80211_connect_bss()`, `cfg80211_connect_result()`, and `cfg80211_connect_timeout()` are compatibility/convenience wrappers.
  - `cfg80211_roamed()`, `cfg80211_port_authorized()`, `cfg80211_disconnected()`, `cfg80211_assoc_comeback()`, `cfg80211_links_removed()`, and `cfg80211_mlo_reconf_add_done()` cover post-association, MLO reconfiguration, and disconnection state.

- Userspace event and netlink helper APIs:
  - RFkill: `wiphy_rfkill_set_hw_state_reason()`, `wiphy_rfkill_set_hw_state()`, `wiphy_rfkill_start_polling()`, and `wiphy_rfkill_stop_polling()`.
  - Vendor/testmode: `__cfg80211_alloc_reply_skb()`, `__cfg80211_alloc_event_skb()`, `__cfg80211_send_event_skb()`, vendor reply/event allocation wrappers, `cfg80211_vendor_cmd_reply()`, `cfg80211_vendor_cmd_get_sender()`, and conditional `CONFIG_NL80211_TESTMODE` wrappers/macros.
  - Management/control port and CQM: `cfg80211_rx_mgmt_ext()`, `cfg80211_rx_mgmt_khz()`, `cfg80211_rx_mgmt()`, `cfg80211_mgmt_tx_status_ext()`, `cfg80211_mgmt_tx_status()`, `cfg80211_control_port_tx_status()`, `cfg80211_rx_control_port()`, RSSI/packet-loss/TX-error/beacon-loss CQM notifiers, and `cfg80211_probe_status()`.
  - DFS/channel/BSS color: radar/CAC/background-CAC notifiers, `cfg80211_ch_switch_notify()`, `cfg80211_ch_switch_started_notify()`, OBSS beacon reporting, and BSS color wrappers around `cfg80211_bss_color_notify()`.
  - TDLS, FT, WoWLAN, critical protocol, external authentication, PMSR, EPCS, incumbent-signal, and NAN notifications are all exposed as driver-callable entry points.

- Interface/device lifecycle and capability helpers:
  - `cfg80211_sinfo_alloc_tid_stats()`, `cfg80211_link_sinfo_alloc_tid_stats()`, `cfg80211_sinfo_release_content()`, `cfg80211_new_sta()`, `cfg80211_del_sta_sinfo()`, `cfg80211_del_sta()`, and `cfg80211_conn_failed()` handle station events and dynamic station-info subobjects.
  - `ieee80211_get_num_supported_channels()`, `cfg80211_check_combinations()`, `cfg80211_iter_combinations()`, `cfg80211_get_radio_idx_by_chan()`, `cfg80211_iftype_allowed()`, `cfg80211_stop_link()`, `cfg80211_stop_iface()`, and `cfg80211_shutdown_all_interfaces()` support interface composition and shutdown.
  - `wiphy_ext_feature_set()` and `wiphy_ext_feature_isset()` manipulate the `wiphy->ext_features` bit array.
  - `cfg80211_unregister_wdev()`, `cfg80211_register_netdevice()`, and `cfg80211_unregister_netdevice()` bridge cfg80211 and netdev lifecycle.

- Diagnostics:
  - `wiphy_printk()` and severity-specific `wiphy_*()` macros forward to `dev_*()` helpers on `wiphy->dev`.
  - `wiphy_vdbg()` compiles to `wiphy_dbg()` under `VERBOSE_DEBUG` and to a dead branch otherwise.
  - `wiphy_WARN()` wraps `WARN()` with `wiphy_name()`.
  - Under `CONFIG_CFG80211_DEBUGFS`, `wiphy_locked_debugfs_read()` and `_write()` provide lock-wrapped debugfs helpers.

## Control Flow

This header chunk has no long-running control flow of its own. Its visible flow is wrapper-based:

- Unit-conversion wrappers normalize API variants:
  - MHz callers are converted to KHz via `MHZ_TO_KHZ()` before dispatching to KHz implementations.
  - KHz channel/frequency helpers use `KHZ_TO_MHZ()` when returning legacy MHz units.
  - OBSS beacon and management RX wrappers convert `freq` from MHz to KHz before filling extended-info structs.

- Structured-notification wrappers reduce duplicate driver code:
  - `cfg80211_inform_bss_frame()` and `cfg80211_inform_bss()` stack-initialize `struct cfg80211_inform_bss` with `chan` and `signal`, then call the `_data()` variants.
  - `cfg80211_connect_bss()` zeroes `struct cfg80211_connect_resp_params`, fills the non-MLO `links[0]`, IE, status, and timeout fields, then dispatches to `cfg80211_connect_done()`.
  - `cfg80211_connect_result()` and `cfg80211_connect_timeout()` specialize `cfg80211_connect_bss()` for explicit status and timeout failure respectively.
  - `cfg80211_rx_mgmt_khz()`, `cfg80211_rx_mgmt()`, and `cfg80211_mgmt_tx_status()` construct extended-info structs and call the `_ext()` variants.

- Event fan-in wrappers encode command selection:
  - `cfg80211_vendor_cmd_alloc_reply_skb()` and vendor/testmode event allocators call common `__cfg80211_alloc_*_skb()` helpers with the correct nl80211 command and attribute.
  - BSS color helpers call `cfg80211_bss_color_notify()` with different `NL80211_CMD_*` event IDs.
  - `cfg80211_radar_event()` and `cfg80211_background_radar_event()` differ only in the `offchan` boolean passed to `__cfg80211_radar_event()`.

- Small validation/control decisions:
  - `cfg80211_find_ie_match()` rejects impossible match-offset combinations through `WARN_ON()` and returns `NULL`.
  - `cfg80211_channel_is_psc()` first requires the 6 GHz band, then checks channel-number modulo 16.
  - `cfg80211_ssid_eq()` warns on null SSID pointers, compares lengths, then uses `memcmp()`.
  - `cfg80211_6ghz_power_type()` switches on HE 6 GHz regulatory control bits and optionally falls back from SP to LPI based on station `client_flags`.
  - `cfg80211_s1g_get_primary_sibling()` validates that a 2 MHz S1G primary exists, computes the primary 1 MHz subchannel index, flips its low bit, and looks up the sibling channel by KHz center frequency.

## State And Ownership

- BSS references are explicit stateful objects. APIs returning `struct cfg80211_bss *` document whether the returned object is reference-counted and must be released by `cfg80211_put_bss()`. Several association/roaming/MLO structures transfer `struct cfg80211_bss *` ownership to cfg80211 on notification.
- `struct cfg80211_connect_resp_params`, `struct cfg80211_roam_info`, `struct cfg80211_rx_assoc_resp_data`, and `struct cfg80211_mlo_reconf_done_data` model multi-link state with `valid_links` or per-link arrays indexed by link ID. Non-MLO paths conventionally use `links[0]`.
- `struct ieee80211_radiotap_iterator` stores mutable parser cursor state. Its underscore-prefixed fields are documented as private to the parser; callers should only inspect public current-argument fields after successful iterator calls.
- SKB ownership differs by API:
  - `ieee80211_amsdu_to_8023s()` consumes/frees the input SKB.
  - Vendor/testmode event and reply send helpers consume the allocated SKB.
  - `cfg80211_rx_control_port()` explicitly does not take ownership of its SKB.
- `cfg80211_sinfo_release_content()` releases dynamic `station_info` subobjects (`pertid` and per-link `pertid`/link allocations) but not the outer `station_info`, which is usually stack-allocated.
- `wiphy_ext_feature_set()` mutates the `wiphy->ext_features` byte array in place. `wiphy_ext_feature_isset()` reads the same indexed byte.
- Locking and sleepability contracts appear in documentation rather than code:
  - Some notifications may sleep and require the corresponding `wdev` mutex.
  - Synchronous regulatory/domain and netdev unregister/register helpers require RTNL and/or wiphy mutex.
  - `cfg80211_reg_can_beacon_relax()` requires the wiphy mutex.
  - `cfg80211_stop_iface()` is asynchronous and documented as lock-free.

## Dependencies

- Core Linux networking and wireless types: `struct wiphy`, `struct wiphy_radio`, `struct wireless_dev`, `struct net_device`, `struct sk_buff`, `struct sk_buff_head`, `struct ethhdr`, `struct ethtool_drvinfo`, `struct file`, `gfp_t`, `loff_t`, and `char __user`.
- IEEE 802.11/cfg80211/nl80211 model types and constants: `struct ieee80211_channel`, `struct cfg80211_chan_def`, `struct ieee80211_supported_band`, `struct ieee80211_rate`, `struct ieee80211_radiotap_header`, `struct ieee80211_mgmt`, `struct cfg80211_bss`, `struct cfg80211_inform_bss`, `struct station_info`, `struct link_station_info`, `struct ieee80211_regdomain`, `struct ieee80211_reg_rule`, many `enum nl80211_*` values, `IEEE80211_MLD_MAX_NUM_LINKS`, `WLAN_EID_EXTENSION`, and channel/regulatory constants.
- Kernel helpers/macros: `MHZ_TO_KHZ()`, `KHZ_TO_MHZ()`, `GENMASK_ULL()`, `BIT()`, `ARRAY_SIZE()`, `WARN_ON()`, `WARN()`, `memset()`, `memcmp()`, `kfree()`, `ether_addr_to_u64()`, `u64_to_ether_addr()`, `u8_get_bits()`, `IS_ENABLED()`, `CONFIG_CFG80211`, `CONFIG_NL80211_TESTMODE`, `CONFIG_CFG80211_DEBUGFS`, `VERBOSE_DEBUG`, and `rfkill_pause_polling()`.
- Implementation dependencies are outside this header, mainly cfg80211/mac80211 source files such as wireless core, scan/BSS handling, regulatory processing, radiotap parsing, nl80211 vendor/testmode event generation, and data-path conversion code.

## Risks And Edge Cases

- Unit confusion is a major integration risk. This chunk mixes MHz and KHz APIs, often preserving both legacy and precise variants. Passing MHz into a KHz API or vice versa will silently select wrong channels/frequencies.
- Reference ownership around BSS objects is subtle. Drivers must release BSS references returned from lookup/inform APIs unless ownership is explicitly transferred through connection, association, roaming, or MLO reconfiguration notification structures.
- MLO callers must keep `valid_links`, per-link arrays, AP MLD addresses, and link IDs coherent. Non-MLO callers must generally leave `valid_links` zero and use `links[0]`.
- Many notification APIs rely on external locking or sleepability constraints. The header documents mutex/RTNL requirements, but inline wrappers do not enforce them.
- SKB lifetime differs per helper; treating a consumed SKB as still owned, or freeing a non-consumed SKB too early, can cause use-after-free or leaks.
- IE parsing helpers only validate that elements fit inside the provided buffer and are large enough for requested byte matches. They intentionally do not validate semantic correctness of element contents.
- `cfg80211_gen_new_bssid()` uses `GENMASK_ULL(max_bssid - 1, 0)`. Callers must provide a sensible nonzero `max_bssid`; this wrapper itself has no guard against invalid shifts.
- `cfg80211_find_ie_match()` has a different offset convention from `cfg80211_find_elem_match()`. The wrapper subtracts 2 when a byte-pointer IE offset is supplied.
- `cfg80211_sinfo_release_content()` frees nested pointers but does not null them. Reusing or releasing the same `station_info` content twice would be unsafe unless callers reset state.
- `wiphy_ext_feature_set()` and `_isset()` assume `ftidx` is within the allocated `ext_features` bitmap. There is no bounds check in the inline helper.
- `cfg80211_s1g_get_primary_sibling()` assumes the primary channel frequency lies inside the S1G operating channel arithmetic. The helper returns `NULL` for unsupported/invalid sibling lookup but does not check every malformed chandef invariant locally.
- `cfg80211_6ghz_power_type()` embeds fallback behavior for `IEEE80211_6GHZ_CTRL_REG_INDOOR_SP_AP`; incorrect `client_flags` can change the regulatory power type selected for station behavior.

## Unresolved Cross-Chunk References

- Earlier chunks define most referenced structs, enums, constants, and macros, including `struct wiphy`, `struct wireless_dev`, `struct cfg80211_chan_def`, `struct cfg80211_inform_bss`, `struct station_info`, `struct link_station_info`, `struct cfg80211_nan_func`, `struct cfg80211_external_auth_params`, `struct cfg80211_pmsr_*`, channel flags, regulatory enums, MLO limits, and nl80211 command/attribute enums.
- Implementations for nearly all non-inline declarations are outside this header, especially radiotap parsing (`net/wireless/radiotap.c` per the comment), regulatory enforcement, scan/BSS database management, nl80211 event allocation/sending, data-path conversion, station notifications, channel-switch/radar/CAC handling, NAN/PMSR/external-auth notifications, and debugfs locking helpers.
- Earlier chunk context is needed to confirm include dependencies and declarations for conversion macros (`MHZ_TO_KHZ`, `KHZ_TO_MHZ`), channel-width calculation (`cfg80211_chandef_get_width()`), and structures closed over by inline wrappers.
- Later source-file content does not exist in this chunk because the include guard closes at line 10751.
