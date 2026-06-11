## `sources/bpf-next/net/mac80211/chan.c`
- Purpose: core mac80211 channel-context manager for creating, sharing, reserving, replacing, assigning, and freeing `ieee80211_chanctx` objects across interfaces, links, and NAN schedule channels.
- Important symbols/configuration: `ieee80211_chanctx_user_iter` plus `for_each_chanctx_user_*` macros drive all user enumeration; `ieee80211_chanreq_*` helpers define equality/compatibility; `replace_state`, `will_be_used`, `reserved_chanctx`, `reserved_ready`, `driver_present`, `radar_required`, and `conf.min_def` are the key state fields.
- Dependencies: heavily coupled to cfg80211 chandef helpers, `ieee80211_local` lists (`interfaces`, `chanctx_list`, `sta_list`), RCU/wiphy locking, driver callbacks in `driver-ops.h`, and rate-control updates via `rate_control_rate_update()`.
- Integration role: this is the state machine behind normal channel use (`_ieee80211_link_use_channel()`), reservation-based channel switch / CSA flows, in-place context replacement, SMPS/radar/min-width recalculation, AP-VLAN chanctx propagation, and exported chanctx iteration APIs.
- Risks: the reservation/replacement flow is stateful and fragile, especially around `replace_state` transitions, `assign_on_failure` / `in_reconfig` paths that may keep going after driver errors, and the mixed RCU + mutex assumptions; bandwidth change notifications are deliberately sequenced before/after driver ops, so reordering would likely break station bandwidth tracking.

## `sources/bpf-next/net/mac80211/debug.h`
- Purpose: compile-time debug/logging facade for mac80211 subsystems.
- Important symbols/configuration: `MAC80211_*_DEBUG` macros are derived from `CONFIG_MAC80211_*_DEBUG`; `CONFIG_MAC80211_MESSAGE_TRACING` switches logging from plain `pr_*`/`wiphy_dbg()` to traced helpers; `link_*` and `link_id_*` macros are MLO-aware and prepend `[link %d]` only for MLD VIFs.
- Dependencies: uses cfg80211/wiphy logging, `ieee80211_vif_is_mld()`, and `DO_ONCE_LITE()` for `link_err_once`.
- Integration role: shared by channel-management, MLME, mesh, power-save, TDLS, STA, and other code paths that need uniform logging without open-coded MLO formatting.
- Risks/study notes: debug category enablement is compile-time, not runtime; log-site behavior differs materially with `CONFIG_MAC80211_MESSAGE_TRACING`, so debugging output volume and call stacks depend on kernel config.

## `sources/bpf-next/net/mac80211/debugfs.c`
- Purpose: creates PHY-wide debugfs files for mac80211 and implements common debugfs read/write helpers.
- Important symbols/configuration: `mac80211_format_buffer()` is the shared small-format read helper; macro families generate readonly files; writable knobs include `aqm`, `airtime_flags`, `aql_txq_limit`, `aql_enable`, `force_tx_status`, `hwflags`, and `reset` under `CONFIG_PM`.
- Dependencies: Linux debugfs, `ieee80211_local` queue/AQL/FQ state, `drv_get_stats()`, static key `aql_disable`, and wiphy/RTNL locking for reset.
- Integration role: `debugfs_hw_add()` populates the top-level per-phy debugfs tree and optional `statistics/` subtree, exposing queueing, power, hw flags, low-level stats, and test knobs.
- Risks/study notes: several writes directly mutate shared fields with minimal parsing/validation; `hwflags_write()` only handles `strict=%d` and maps `0` to setting `IEEE80211_HW_STRICT` and `1` to clearing it, which is easy to misread.

## `sources/bpf-next/net/mac80211/debugfs.h`
- Purpose: declaration wrapper for global mac80211 debugfs support.
- Important symbols/configuration: `debugfs_hw_add()` and `mac80211_format_buffer()` exist only under `CONFIG_MAC80211_DEBUGFS`; otherwise `debugfs_hw_add()` compiles to a no-op.
- Dependencies: includes `ieee80211_i.h` for `ieee80211_local`.
- Integration role: lets other compilation units call debugfs helpers without scattering `#ifdef CONFIG_MAC80211_DEBUGFS`.
- Study notes: only `mac80211_format_buffer()` lacks a non-debugfs stub because callers are also expected to be debugfs-gated.

## `sources/bpf-next/net/mac80211/debugfs_key.c`
- Purpose: per-key debugfs implementation for inspecting and, in limited cases, mutating key state.
- Important symbols/configuration: macro-generated files expose `keylen`, `keyidx`, `hw_key_idx`, `flags`, `ifindex`; custom handlers expose cipher OUI/type, raw key bytes, per-cipher TX/RX packet numbers, replay counters, MIC/ICV counters, and writable `tx_spec`.
- Dependencies: `struct ieee80211_key`, cipher constants, atomic PN storage, debugfs symlink support, and shared formatter from `debugfs.c`.
- Integration role: `ieee80211_debugfs_key_add/remove()` manages per-key directories under the PHY `keys/` tree; `ieee80211_debugfs_key_update_default()` and related helpers wire per-interface symlinks to default keys.
- Risks: `key` exposes raw key material in hex, so this is strictly a debugging surface; write support is cipher-specific and intentionally rejects/ignores many cases; directory naming uses a process-global monotonic `keycount`, so names are debug identities, not stable key indexes.

## `sources/bpf-next/net/mac80211/debugfs_key.h`
- Purpose: public declarations/stubs for key-related debugfs helpers.
- Important symbols/configuration: add/remove/update-default helpers are real only with `CONFIG_MAC80211_DEBUGFS`; otherwise all compile to empty inlines.
- Dependencies: relies on forward-visible `ieee80211_key` / `ieee80211_sub_if_data` types.
- Integration role: used from key-management code without local `#ifdef` clutter.
- Study notes: the API covers both lifecycle and symlink maintenance for default unicast/multicast/mgmt/beacon keys.

## `sources/bpf-next/net/mac80211/debugfs_netdev.c`
- Purpose: per-interface and per-link debugfs implementation, including common formatter/parser plumbing for `ieee80211_sub_if_data` and `ieee80211_link_data`.
- Important symbols/configuration: `ieee80211_if_read_*` / `write_*` wrappers funnel accesses through `wiphy_locked_debugfs_{read,write}`; large macro sets generate files for rate masks, flags/state, power, SMPS, TSF, U-APSD, TDLS wider BW, active links, mesh stats/config, AQM, etc.; `ieee80211_debugfs_add_netdev()` and `ieee80211_link_debugfs_add()` build the directory layout.
- Dependencies: debugfs, wiphy-locked helper APIs, many core mac80211 entry points (`__ieee80211_request_smps_mgd`, `ieee80211_set_active_links`, `ieee80211_tx_skb`, `drv_*` debugfs hooks), and interface-type state in `ieee80211_sub_if_data`.
- Integration role: exposes live knobs per VIF/link and recreates/removes driver-owned debugfs fragments when interfaces or MLO link sets change.
- Risks: `ieee80211_if_write_link_handler()` casts `void *data` to `struct ieee80211_if_write_sdata_data` instead of `struct ieee80211_if_write_link_data`, so link-write handlers are type-mismatched and worth auditing first; many writers directly modify runtime behavior and depend on interface state checks rather than stronger transactional logic.

## `sources/bpf-next/net/mac80211/debugfs_netdev.h`
- Purpose: declarations/stubs for interface/link debugfs lifecycle helpers.
- Important symbols/configuration: netdev add/remove/rename/recreate and per-link add/remove plus driver-subtree add/remove are all `CONFIG_MAC80211_DEBUGFS` gated.
- Dependencies: `ieee80211_i.h`.
- Integration role: central include for code that needs to rebuild debugfs trees when VIFs or links change.
- Study notes: the API distinguishes between core tree management and driver-owned subtree refresh.

## `sources/bpf-next/net/mac80211/debugfs_sta.c`
- Purpose: station and link-station debugfs support, including queueing stats, AMPDU control, airtime/AQL state, and verbose HT/VHT/HE/EHT capability dumps.
- Important symbols/configuration: station files include `flags`, `aid`, `num_ps_buf_frames`, `last_seq_ctrl`, `agg_status`, `aqm`, `airtime`, optional `aql`; link-station files include `addr` plus `{ht,vht,he,eht}_capa` and RX counters.
- Dependencies: shared formatter/debugfs helpers, `sta_info` / `link_sta_info`, driver debugfs hooks, wiphy-locked debugfs read/write helpers for BA-session control, and numerous 802.11 capability bit definitions.
- Integration role: adds debugfs trees under per-netdev `stations/`, then optionally per-link subdirectories for MLO stations; driver-specific link-station debugfs is layered on top.
- Risks: capability dump code is large and hand-decoded, so it is easy for new spec bits to lag; `agg_status` is an active control surface for starting/stopping BA sessions; `ieee80211_link_sta_debugfs_remove()` special-cases deflink by clearing `sta->debugfs_dir`, which is subtle and worth checking against station teardown ordering.

## `sources/bpf-next/net/mac80211/debugfs_sta.h`
- Purpose: declarations/stubs for station and link-station debugfs helpers.
- Important symbols/configuration: add/remove helpers for both station scopes, plus driver-subtree add/remove, are compiled out when `CONFIG_MAC80211_DEBUGFS` is disabled.
- Dependencies: includes `sta_info.h`.
- Integration role: used by STA lifecycle code and driver wrapper code.
- Study notes: the split between STA-level and link-STA-level APIs mirrors mac80211’s MLO structure.

## `sources/bpf-next/net/mac80211/driver-ops.c`
- Purpose: out-of-line wrappers around `local->ops` callbacks, adding tracing, lock assertions, state bookkeeping, and some debugfs coordination.
- Important symbols/configuration: lifecycle wrappers (`drv_start/stop`, interface add/remove/change), STA state transitions, TSF ops, chanctx assign/unassign/switch, link info updates, and link-set change helpers are the main non-inline entry points here.
- Dependencies: `trace.h`, `check_sdata_in_driver()`/`get_bss_sdata()` from `driver-ops.h`, debugfs helper modules, and the driver ops table in `ieee80211_local`.
- Integration role: central driver boundary for code paths that need more than a thin inline wrapper, especially where state bits (`started`, `IEEE80211_SDATA_IN_DRIVER`, `driver_present`) or debugfs side effects must be synchronized with driver callbacks.
- Risks: several paths intentionally modify mac80211-visible state before/after driver calls, so ordering matters; chanctx switching also flips `driver_present` state on success, making this file part of the chanctx ownership contract.

## `sources/bpf-next/net/mac80211/driver-ops.h`
- Purpose: primary wrapper layer for mac80211-to-driver callbacks, mostly as `static inline` helpers with tracepoints, lockdep assertions, guards, and fallback semantics.
- Important symbols/configuration: `check_sdata_in_driver()` and `get_bss_sdata()` are foundational; wrappers cover config, scan, keying, stats, PS/TWT, channel switch, remain-on-channel, NAN, PMSR, forwarding-path offload, link activation, debugfs hooks, and chanctx driver presence tracking.
- Dependencies: `net/mac80211.h`, `ieee80211_i.h`, `trace.h`, optional debugfs modules, FIPS checks, and many driver callback pointers in `local->ops`.
- Integration role: nearly every mac80211 subsystem calls into drivers through this header, so it encodes common conventions such as “inactive link => no-op”, “missing op => `-EOPNOTSUPP` or silent fallback”, and “set/clear `ctx->driver_present` around chanctx add/remove/switch”.
- Risks/study notes: behavior is intentionally non-uniform across wrappers, so callers must know which APIs no-op, which return errors, and which require `IEEE80211_SDATA_IN_DRIVER`; many helpers also normalize AP_VLAN to the parent AP via `get_bss_sdata()`.

## `sources/bpf-next/net/mac80211/drop.h`
- Purpose: enumerates mac80211 RX drop reasons and encodes them as bitwise `ieee80211_rx_result` values tied to the generic skb drop-reason subsystem.
- Important symbols/configuration: `MAC80211_DROP_REASONS_UNUSABLE(R)` is the single source of reason names; the dual enums (`___mac80211_drop_reason` and `mac80211_drop_reason`) preserve sparse typing; `RX_RES_IS_UNUSABLE()` tests the subsystem class.
- Dependencies: `<net/dropreason.h>` and skb drop-reason encoding macros.
- Integration role: gives RX handlers precise, namespaced reasons for unusable frames while keeping `RX_CONTINUE` / `RX_QUEUED` in the same typed result space.
- Risks/study notes: numbering is layout-sensitive and partially documented by comments (`0x10`, `0x20`, etc.), so edits should preserve ordering unless all dependent tooling and diagnostics are updated.

## `sources/bpf-next/net/mac80211/eht.c`
- Purpose: handles EHT capability parsing into station state and processes EML operation mode notification action frames.
- Important symbols/configuration: `ieee80211_eht_cap_ie_to_sta_eht_cap()` validates/copies EHT fixed fields, MCS/NSS, and PPE thresholds, then updates bandwidth and 2.4 GHz max MPDU/AMSDU state; `ieee80211_rx_eml_op_mode_notif()` validates EMLSR/EMLMR combinations and lengths, fills `ieee80211_eml_params`, and calls `drv_set_eml_op_mode()`.
- Dependencies: HE/EHT capability helpers (`ieee80211_eht_mcs_nss_size()`, `ieee80211_eht_ppe_size()`), cfg80211 iftype extended capabilities, station lookup, and transmit path helper `ieee80211_tx_skb()`.
- Integration role: part of association/capability negotiation for EHT peers and part of protected EHT action-frame receive handling for MLO operation mode changes.
- Risks: capability parsing is length- and bitfield-sensitive and bails out silently on many invalid combinations; EML processing requires link validity and active-link subset checks, so debugging failures should start with `status->link_id`, `active_links`, and peer `eml_capabilities`.
