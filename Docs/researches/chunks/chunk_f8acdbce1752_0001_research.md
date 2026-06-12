# Chunk Research: chunk_f8acdbce1752_0001

Source path: `sources/linux/include/net/cfg80211.h`  
Line range: 1-7165

## Scope And Role

This chunk is the first 7,165 lines of Linux's public cfg80211 kernel header. It defines most of the driver-facing 802.11 configuration ABI between cfg80211/nl80211 and wireless drivers: hardware capability structures, channel/rate helpers, AP/STA/mesh/IBSS/OCB/NAN/PMSR parameter packets, the `struct cfg80211_ops` callback table, and the core `struct wiphy` and `struct wireless_dev` state objects.

The file is declarative but not passive: it contains many inline helpers and callback contracts that define runtime locking, ownership, state transitions, and async completion obligations. The chunk ends at the start of the utility-function section, after `ieee80211_channel_equal()` and before the full `ieee80211_channel_to_khz()` declaration/body.

## APIs And Data Declarations

Major declarations visible in this chunk:

- Hardware capability and channel/rate data:
  - `enum ieee80211_channel_flags`, `struct ieee80211_channel`, DFS constants, and regulatory/power fields used by cfg80211 channel validation and reporting.
  - `enum ieee80211_rate_flags`, `struct ieee80211_rate`, HT/VHT/HE/EHT/UHR/S1G capability structures, EDMG support, and `struct ieee80211_supported_band`.
  - Inline lookup helpers for per-iftype band data and HE/EHT/UHR capabilities.

- Channel definition and validation API:
  - `struct cfg80211_chan_def`, `struct cfg80211_bitrate_mask`, TID configuration structs, FILS AAD and hardware timestamp settings.
  - Inline helpers `cfg80211_get_chandef_type()`, `cfg80211_chandef_identical()`, `cfg80211_chandef_is_edmg()`, `cfg80211_chandef_is_s1g()`, `cfg80211_chandef_get_width()`, and `ieee80211_chandef_max_power()`.
  - External validators and serializers: `cfg80211_chandef_create()`, `cfg80211_chandef_compatible()`, `nl80211_chan_width_to_mhz()`, `cfg80211_chandef_valid()`, `cfg80211_chandef_usable()`, DFS helpers, `cfg80211_chandef_primary()`, `nl80211_send_chandef()`, and `cfg80211_any_usable_channels()`.

- Action/configuration parameter structs:
  - Interface/key/crypto/AP data: `vif_params`, `key_params`, `cfg80211_crypto_settings`, MBSSID/RNR/beacon structs, ACL structs, FILS discovery, unsolicited probe response, S1G short beacon, AP start/update, CSA, and color-change settings.
  - Station and link-station data: `link_station_parameters`, `link_station_del_parameters`, `station_parameters`, `station_del_parameters`, `cfg80211_ttlm_params`, station type enum, `cfg80211_check_station_change()`, `rate_info`, BSS parameter stats, TXQ/TID stats, `link_station_info`, and `station_info`.
  - SAR capability/request structs and `cfg80211_get_station()` with a `CONFIG_CFG80211` stub returning `-ENOENT` when cfg80211 is disabled.
  - Monitor flags, mesh path info, BSS parameter controls, mesh configuration/setup, OCB setup, and TX queue parameters.

- Scan, BSS, authentication, association, and connection contracts:
  - `cfg80211_ssid`, `cfg80211_scan_info`, 6 GHz scan parameters, `cfg80211_scan_request`, `get_random_mask_addr()`, match sets, scheduled scan plans, BSS selection adjustment, and scheduled scan request data.
  - BSS data/reporting objects: `cfg80211_inform_bss`, `cfg80211_bss_ies`, and `cfg80211_bss`; plus `ieee80211_bss_get_elem()` and inline `ieee80211_bss_get_ie()`.
  - Auth/assoc/deauth/disassoc request structs, MLO association link/reconfiguration structs, IBSS parameters, BSS selection, connection parameters, and connection-update flags.

- Power management, offload, and management-plane packets:
  - PMKSA, WoWLAN TCP/trigger/wakeup structs, coalescing, GTK rekey, FT IE update, management TX parameters, QoS map, PMK configuration, external auth, OWE update, management frame registration data, and DSCP/QoS map definitions.

- NAN and peer-measurement APIs:
  - NAN documentation and dependency ordering.
  - NAN config, local/peer schedule, function filters/functions, change flags, and constants.
  - FTM responder stats, PMSR request/result/capability data, including flexible peer arrays and per-result validity bitfields.

- Driver callback table:
  - `struct cfg80211_ops` is the central backend interface, covering suspend/resume, virtual interface lifecycle, MLO links, keys, AP lifecycle, stations, mesh paths, scans, MLME/auth/assoc/connect/disconnect, IBSS/OCB, wiphy params, TX power, survey, ROC/mgmt TX, CQM, scheduled scan, TDLS, radar/CAC, channel switch, QoS, NAN, PMK/external auth/control port, PMSR, OWE, mesh probing, TID/SAR/FILS/hardware timestamp, link-station, TTL mapping, radio mask, MLO reconfiguration, and EPCS.
  - `CONFIG_NL80211_TESTMODE` conditionally adds testmode callbacks.

- Hardware registration state:
  - `enum wiphy_flags`, interface-combination types, TX/RX subtype masks, WoWLAN/coalesce support, vendor command structs, per-iftype extended capabilities, AKM suites, multi-radio descriptions, NAN capabilities, `CFG80211_HW_TIMESTAMP_ALL_PEERS`, and the large `struct wiphy`.
  - Registration helpers: `wiphy_new_nm()`, inline `wiphy_new()`, `wiphy_register()`, `wiphy_unregister()`, `wiphy_free()`, `wiphy_net()`, `wiphy_net_set()`, `wiphy_priv()`, `priv_to_wiphy()`, `set_wiphy_dev()`, `wiphy_dev()`, and `wiphy_name()`.
  - Locking/RCU helpers: `lockdep_assert_wiphy`, `rcu_dereference_wiphy`, `wiphy_dereference`, `get_wiphy_regdom()`, `wiphy_lock()`, `wiphy_unlock()`, and `DEFINE_GUARD(wiphy, ...)`.
  - Wiphy work abstractions: `wiphy_work`, delayed work, hrtimer work, their init/queue/cancel/flush/pending APIs, and timer entry points.
  - `enum ieee80211_ap_reg_power` and `struct wireless_dev`, plus `wdev_address()`, `wdev_running()`, `wdev_priv()`, `wdev_chandef()`, `WARN_INVALID_LINK_ID()`, `for_each_valid_link()`, and `ieee80211_channel_equal()`.

## Control Flow

This header defines control flow primarily through callback contracts and inline helper branches:

- Device registration flow is `wiphy_new()`/`wiphy_new_nm()` allocation, driver population of pre-registration `struct wiphy` fields, `set_wiphy_dev()`, `wiphy_register()`, operation through `cfg80211_ops`, then `wiphy_unregister()` and `wiphy_free()`.
- Userspace nl80211 requests are translated by cfg80211 into `cfg80211_ops` calls. The callback documentation states that all operations are invoked with the wiphy mutex held, with RTNL held only for documented netdev-changing paths.
- Several operations are asynchronous by contract. Examples include `scan()` followed by `cfg80211_scan_done()`, `abort_scan()` requiring scan completion notification, `connect()` followed by connect result/timeout or roamed notification, `disconnect()` followed by disconnected/timeout notification, `remain_on_channel()` followed by ready/cancel/expiry notifications, `probe_client()` followed by probe status, scheduled scan stop rules, NAN function ownership handoff, and MLO reconfiguration completion/removal notifications.
- Inline channel helpers branch on enum values:
  - `cfg80211_get_chandef_type()` converts only NOHT/HT20/HT40 chandefs and warns/defaults for unsupported widths.
  - `cfg80211_chandef_identical()` compares all meaningful fields except EDMG, so EDMG identity must be handled by other validation paths if relevant.
  - `ieee80211_chandef_max_power()` adjusts regulatory power for 5 MHz and 10 MHz chandefs and otherwise returns channel max power.
  - `get_random_mask_addr()` randomizes MAC bytes and then restores masked bits from the requested address.
- `wiphy_work` control flow wraps asynchronous work so queued functions run under the wiphy mutex and cannot be running after a caller acquires `wiphy_lock()`. Delayed and hrtimer variants queue ordinary `wiphy_work` from timers.
- `for_each_valid_link()` iterates one pseudo-link for non-MLO devices (`valid_links == 0`) or each set bit in the MLO valid-link bitmap.

## State And Ownership

Important state surfaces:

- `struct wiphy` is the physical device registry object. Before registration, drivers own capability fields such as permanent addresses, interface modes, bands, cipher/AKM suites, scan limits, feature bits, regulatory notifier, extended capabilities, WoWLAN/coalesce/vendor data, SAR/PMSR/NAN caps, multi-radio data, and hardware timestamp limits. After registration, cfg80211 owns or treats as read-only fields such as `regd`, `dev`, `registered`, `debugfsdir`, `wdev_list`, and network namespace state.
- `struct wireless_dev` is per-interface state. Drivers allocate it for netdev-backed interfaces via `net_device.ieee80211_ptr` or return it for non-netdev interfaces. cfg80211 owns most list/event/connection/CQM/PMSR/private state inside it; driver-visible fields include `wiphy`, `iftype`, `use_4addr`, `address` for non-netdev devices, running state for non-netdev devices, MLO `links`, `valid_links`, and `radio_mask`.
- `struct cfg80211_ops` does not hold state itself, but it is the dispatch table binding wiphy state to driver implementation. The callback arguments pass short-lived request structures, long-lived objects (`wiphy`, `wireless_dev`, `net_device`), and in a few places ownership-transfer objects.
- Flexible arrays and counted members appear throughout: TID configs, ACL MAC lists, MBSSID/RNR elements, SAR specs, scan channels, scheduled scan channels, coalesce rules, WoWLAN net-detect matches, NAN local channels, PMSR peers. Callers must allocate these as a single object with enough trailing storage.
- `cfg80211_bss` and BSS IE structures carry RCU-protected pointers (`pub.ies`, `beacon_ies`, `proberesp_ies`) and timestamps. Consumers must respect cfg80211 BSS lifetime APIs in later chunks/implementation files.
- `station_info` and `link_station_info` use `filled` bitmaps to signal which members are valid. Many nested stats are only meaningful when corresponding flags or pointers are set.
- MLO state is split across request structures, `station_info.links[]`, `wireless_dev.links[]`, `valid_links`, and callback `link_id` parameters. Non-MLO is commonly represented as `link_id == -1`, `valid_links == 0`, or a single iteration through `for_each_valid_link()`.
- WoWLAN, coalesce, scheduled scan, NAN, and PMSR request data often contain embedded pointers whose lifetime is governed by the callback contract rather than by the struct type itself.

## Dependencies

Header dependencies:

- Linux core headers for devices, netdevs, ethtool, debugfs, list, bug/WARN helpers, netlink/skbuff, rfkill, namespace helpers, timers/hrtimers/workqueues, mutexes, spinlocks, RCU, flexible array annotations, and random bytes.
- UAPI and wireless definitions from `<linux/nl80211.h>`, `<linux/ieee80211.h>`, `<linux/if_ether.h>`, `<uapi/linux/rfkill.h>`, and `<net/regulatory.h>`.
- Many constants and types not declared in this chunk: `NUM_NL80211_BANDS`, `NL80211_*` enums/feature bits, `IEEE80211_*` frame/capability constants, `ETH_ALEN`, `struct net_device`, `struct sk_buff`, `struct socket`, `struct regulatory_request`, `struct ieee80211_regdomain`, `struct nla_policy`, `struct netlink_callback`, `struct iw_handler_def`, and more.
- Build-time options:
  - `CONFIG_CFG80211` controls whether `cfg80211_get_station()` is externally available or stubbed.
  - `CONFIG_PM` controls WoWLAN fields in `struct wiphy`.
  - `CONFIG_CFG80211_WEXT` controls wireless-extension fields in `wiphy` and `wireless_dev`.
  - `CONFIG_NL80211_TESTMODE` controls testmode callbacks in `cfg80211_ops`.
- Runtime dependencies include nl80211 request parsing, regulatory code, cfg80211 BSS cache implementation, netdevice registration notifiers, and driver implementations of the operation table.

## Risks And Edge Cases

- Locking is central and easy to violate. `cfg80211_ops` callbacks run under the wiphy mutex, and the header explicitly warns that RTNL cannot generally be acquired from handlers. Work helpers have special cancellation/flush rules that assume callers hold the wiphy mutex.
- Many pointer fields reference buffers owned by cfg80211 or userspace parsing code and are valid only during a callback. Driver code must not retain them unless the specific contract transfers ownership, as with successful `add_nan_func()`.
- Async operation completion is contract-driven rather than enforced by the type system. Missing calls such as scan done, connect result/timeout, ROC ready/completion, or PMSR abort/result cleanup can leave cfg80211/userspace state stuck.
- `filled` and validity bitfields must gate reads from report structs. Unset fields in station, link-station, survey, FTM, PMSR, and stats data are undefined or meaningless.
- MLO uses multiple sentinel conventions. Mixing `-1`, `0`, positive link IDs, and `valid_links` bitmaps can target the wrong link or trigger `WARN_INVALID_LINK_ID()`.
- Flexible array structs require precise allocation sizes. Incorrect `n_*` counters can under-allocate, overrun, or make cfg80211 serialize uninitialized data.
- Channel definitions combine `chan`, width, frequency offsets, puncturing, EDMG, S1G flags, DFS state, and regulatory flags. Helpers cover only portions of validity; drivers must still call cfg80211 validators before accepting channel changes.
- Capability advertisements in `struct wiphy` must match implemented callbacks. Advertising a feature without the corresponding operation, limits, or support arrays can expose unusable nl80211 commands.
- Several comments identify driver-side validation responsibility, notably `change_station()` flag combinations, NAN capability/schedule consistency, channel switch feasibility, TDLS channel switch state, and MLO reconfiguration completion.
- The chunk boundary cuts the utility-function section before the `ieee80211_channel_to_khz()` implementation/declaration is complete, so later frequency-conversion helpers cannot be assessed from this chunk alone.

## Unresolved Cross-Chunk References

- Utility functions after `ieee80211_channel_equal()` continue beyond line 7165, starting with `ieee80211_channel_to_khz`; later chunks must cover frequency conversion and remaining cfg80211 helper APIs.
- Event/reporting functions referenced by callback contracts are outside this chunk, including scan completion, BSS informing, connect/disconnect/roam notifications, remain-on-channel notifications, probe status, NAN cleanup/events, PMSR result handling, MLO link reconfiguration completion, and interface stop/removal helpers.
- The implementations of declared validators and helpers (`cfg80211_chandef_*`, `cfg80211_check_station_change()`, BSS lookup helpers, wiphy work queues, registration/unregistration, regdomain access) are in other source files.
- Full lifecycle rules for `cfg80211_bss`, `cfg80211_internal_bss`, `cfg80211_conn`, `cfg80211_cached_keys`, and `cfg80211_cqm_config` require later chunks or implementation files.
- Later chunks likely define additional exported cfg80211 APIs that operate on the `wiphy` and `wireless_dev` state introduced here, so this report should be merged with subsequent chunk reports before making whole-file conclusions.
