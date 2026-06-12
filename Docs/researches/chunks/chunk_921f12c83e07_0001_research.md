# Chunk Research: chunk_921f12c83e07_0001

Source path: `sources/linux/include/net/mac80211.h`
Line range: 1-6413

## Scope

This chunk covers the first 6413 lines of the public mac80211 driver interface header. It defines the driver-facing contract between mac80211 and low-level 802.11 drivers: high-level documentation, hardware/VIF/STA/channel/key/TX/RX state structures, capability flags, callback declarations in `struct ieee80211_ops`, allocation/registration APIs, RX/TX status entry points, power-save helpers, beacon/template generation APIs, TKIP/key-sequence helpers, queue control helpers, scan completion notifications, and the start of interface-iteration documentation.

This is a declaration-heavy chunk rather than executable implementation. Most control flow is specified as callback ordering, ownership rules, context constraints, and field invariants. The range ends at line 6413 in the middle of the comment for `ieee80211_iterate_active_interfaces`, so the complete interface-iteration API family continues outside this chunk.

## Major APIs And Entry Points

- Header setup and documentation: the header guard, Linux/mac80211/cfg80211 includes, and `DOC:` sections establish interrupt restrictions, frame format expectations, the mac80211 workqueue, software TX queueing, and hardware timestamping semantics.
- Queue and channel primitives: `enum ieee80211_max_queues`, `enum ieee80211_ac_numbers`, `struct ieee80211_tx_queue_params`, `enum ieee80211_chanctx_change`, `struct ieee80211_chan_req`, `struct ieee80211_chanctx_conf`, `enum ieee80211_chanctx_switch_mode`, and `struct ieee80211_vif_chanctx_switch` define hardware queue counts, QoS parameters, channel requests, channel-context driver private data, and channel-context switch inputs.
- BSS/VIF state APIs: `enum ieee80211_bss_change`, `struct ieee80211_bss_conf`, NAN schedule structures, `struct ieee80211_vif_cfg`, negotiated TTLM structures, and `struct ieee80211_vif` describe mutable per-link/per-interface configuration passed to callbacks such as `bss_info_changed`, `vif_cfg_changed`, `link_info_changed`, and channel-context assignment callbacks.
- Event notification types: `enum ieee80211_event_type`, RSSI/MLME/BA event structures, and `struct ieee80211_event` provide payloads for driver `event_callback`.
- TX metadata APIs: `enum mac80211_tx_info_flags`, `enum mac80211_tx_control_flags`, `enum mac80211_tx_status_flags`, `enum mac80211_rate_control_flags`, `struct ieee80211_tx_rate`, `struct ieee80211_tx_info`, `struct ieee80211_rate_status`, and `struct ieee80211_tx_status` define `skb->cb` transmit control/status layout, retry rates, MLO link encoding, status reporting, and optional extended rate/power status.
- RX metadata APIs: `enum mac80211_rx_flags`, `enum mac80211_rx_encoding_flags`, `enum mac80211_rx_encoding`, `struct ieee80211_rx_status`, and `ieee80211_rx_status_to_khz()` define `skb->cb` receive metadata, including crypto validation, radiotap details, timestamps, bandwidth/encoding, EHT/UHR-specific rate info, and MLO link id tagging.
- Hardware configuration APIs: `enum ieee80211_conf_flags`, `enum ieee80211_conf_changed`, `enum ieee80211_smps_mode`, `struct ieee80211_conf`, `struct ieee80211_channel_switch`, `enum ieee80211_hw_flags`, and `struct ieee80211_hw` define global hardware configuration, capability bits, driver private area sizing, advertised features, aggregation limits, netdev features, LED/radiotap settings, NAN limits, airtime weight, MTU, and power-level tables.
- Key/security APIs: `enum ieee80211_key_flags`, `struct ieee80211_key_conf`, `struct ieee80211_key_seq`, and `enum set_key_cmd` specify how mac80211 uploads/removes keys, reports crypto requirements, stores TX PN, exposes RX sequence counters, and handles TKIP/CCMP/GCMP/CMAC/GMAC/HW-only sequence formats.
- Station/TXQ APIs: `enum ieee80211_sta_state`, `enum ieee80211_sta_rx_bandwidth`, `struct ieee80211_sta_rates`, `struct ieee80211_sta_txpwr`, `struct ieee80211_sta_aggregates`, `struct ieee80211_link_sta`, `struct ieee80211_sta`, `struct ieee80211_tx_control`, and `struct ieee80211_txq` define station lifecycle state, link-station state, MLO link pointers, RCU lifetime rules, per-TID queues, and driver private queue storage.
- Driver callbacks: `struct ieee80211_ops` is the central mac80211-to-driver vtable. It declares TX, start/stop, PM, interface add/remove/change, config changes, BSS/link/vif change notification, AP start/stop, filtering, key handling, scans, station lifecycle, TX queue config, TSF, AMPDU actions, testmode, flush, channel switch, remain-on-channel, ethtool stats, management TX preparation, channel contexts, reconfig completion, NAN, PMSR/FTM/TWT, TID config, offloads, MLO link changes, timestamping, TC/flow offload, TTLM negotiation, interface-prep, and EML mode callbacks.
- Registration and lifecycle APIs: `ieee80211_alloc_hw_nm()`, `ieee80211_alloc_hw()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, `ieee80211_free_hw()`, `ieee80211_restart_hw()`, `wiphy_to_ieee80211_hw()`, `SET_IEEE80211_DEV()`, and `SET_IEEE80211_PERM_ADDR()` define device creation, binding to `wiphy`, registration, restart, and cleanup.
- RX/TX handoff APIs: `ieee80211_rx_list()`, `ieee80211_rx_napi()`, `ieee80211_rx()`, `ieee80211_rx_irqsafe()`, `ieee80211_rx_ni()`, `ieee80211_tx_status_skb()`, `ieee80211_tx_status_ext()`, `ieee80211_tx_status_noskb()`, `ieee80211_tx_status_ni()`, and `ieee80211_tx_status_irqsafe()` are the driver-to-mac80211 datapath completion interfaces visible in this range.
- Power-save and buffering APIs: `ieee80211_sta_ps_transition()`, `ieee80211_sta_ps_transition_ni()`, `ieee80211_sta_pspoll()`, `ieee80211_sta_uapsd_trigger()`, `ieee80211_sta_set_buffered()`, and `ieee80211_report_low_ack()` let AP-mode drivers report station sleep/wake, PS-Poll, U-APSD triggers, driver-buffered frames, and low-ACK events.
- Template and frame generation APIs: `ieee80211_beacon_get_template()`, `ieee80211_beacon_get_template_ema_index()`, `ieee80211_beacon_get_template_ema_list()`, `ieee80211_beacon_free_ema_list()`, `ieee80211_beacon_get_tim()`, `ieee80211_beacon_get()`, beacon countdown/color/CSA helpers, `ieee80211_proberesp_get()`, `ieee80211_pspoll_get()`, `ieee80211_nullfunc_get()`, `ieee80211_probereq_get()`, RTS/CTS-to-self helpers, duration calculators, and `ieee80211_get_buffered_bc()` supply driver templates for firmware/hardware offload.
- Crypto helper APIs: TKIP P1K/P2K helpers, `ieee80211_tkip_add_iv()`, RX key sequence get/set, `ieee80211_gtk_rekey_add()`, `ieee80211_gtk_rekey_notify()`, `ieee80211_key_mic_failure()`, and `ieee80211_key_replay()` expose key-state manipulation needed for TKIP offload, WoWLAN GTK rekey, and crypto counters.
- Queue/scan APIs: `ieee80211_wake_queue()`, `ieee80211_stop_queue()`, `ieee80211_queue_stopped()`, `ieee80211_stop_queues()`, `ieee80211_wake_queues()`, `ieee80211_scan_completed()`, `ieee80211_sched_scan_results()`, `ieee80211_sched_scan_stopped()`, `enum ieee80211_interface_iteration_flags`, and `ieee80211_iterate_interfaces()` start the iteration and scan-notification section.

## Control Flow And Contracts

### Driver Initialization And Registration

Drivers allocate one `struct ieee80211_hw` with `ieee80211_alloc_hw_nm()` or the inline `ieee80211_alloc_hw()`, passing private-data size and an `ieee80211_ops` callback table. Before `ieee80211_register_hw()`, the driver fills `hw->wiphy`, hardware capability flags, queue counts, private-data sizes, aggregation limits, supported bands/rates, permanent address via `SET_IEEE80211_PERM_ADDR()`, and device parent via `SET_IEEE80211_DEV()`. LED throughput triggers must also be created before registration if `CONFIG_MAC80211_LEDS` is enabled.

After registration, mac80211 drives state through `ieee80211_ops`: `start`/`stop` wrap hardware operation, `add_interface`/`remove_interface` allocate and free VIF resources, station callbacks manage peers, config callbacks apply global PHY changes, and scan/AP/channel-context callbacks move the hardware through operational modes. Unregistration must precede `ieee80211_free_hw()`.

### TX Path

mac80211 queues frames through `ops->tx()` or through the intermediate TXQ mechanism when drivers implement `wake_tx_queue`. Each outgoing `skb` carries `struct ieee80211_tx_info` in `skb->cb`, accessed by `IEEE80211_SKB_CB()`. The control portion includes selected rates, RTS/CTS settings, VIF/key pointers, control flags, enqueue time, and MLO link override bits. Drivers may use `ieee80211_get_tx_rate()`, `ieee80211_get_rts_cts_rate()`, and `ieee80211_get_alt_retry_rate()` to translate rate indexes into `wiphy->bands[band]->bitrates[]`.

After transmission, the driver reports completion with one of the TX status APIs. `ieee80211_tx_status_skb()` consumes the original skb; `ieee80211_tx_status_ext()` can carry an `ieee80211_tx_status` with explicit station, rate-status array, ACK timestamp, and free list; `ieee80211_tx_status_noskb()` wraps the extended path for hardware that cannot map status to a specific skb. `_ni` wrappers disable BHs for process context, while `_irqsafe` defers from hard IRQ context.

Status paths have strict mixing constraints: for a single hardware instance, drivers must not mix normal, `_ni`, and `_irqsafe` status paths. They also must not run TX status concurrently with non-IRQ RX handoff paths. `ieee80211_tx_info_clear_status()` preserves rate slots but clears status and driver data, so drivers relying on `driver_data` must restore it.

### RX Path

Drivers pass received frames with `ieee80211_rx_list()`, `ieee80211_rx_napi()`, `ieee80211_rx()`, `ieee80211_rx_ni()`, or `ieee80211_rx_irqsafe()`. `struct ieee80211_rx_status` is stored in `skb->cb`, accessed by `IEEE80211_SKB_RXCB()`, and reports channel, RSSI, timestamp, chain signals, encoding, bandwidth, radiotap flags, crypto state, aggregation details, zero-length PSDU type, and MLO link id validity.

The RX APIs distinguish context. `ieee80211_rx_napi()` and `ieee80211_rx_list()` cannot be called in hard IRQ context and require per-hardware serialization; `ieee80211_rx_list()` also requires BH disabled and RCU read lock. `ieee80211_rx_ni()` is a process-context wrapper that disables BHs. `ieee80211_rx_irqsafe()` is the only RX handoff intended for IRQ context in this chunk, and it cannot be mixed with the non-IRQ-safe RX APIs on the same hardware.

### Interface, Link, And Channel Context Flow

`struct ieee80211_vif` holds global interface data plus `link_conf[]` RCU pointers for MLO per-link BSS configuration. Non-MLO interfaces have `valid_links == 0` and use link 0 semantics; MLO interfaces expose `valid_links`, `active_links`, `dormant_links`, `suspended_links`, and negotiated TTLM mappings. Inline helpers `ieee80211_vif_usable_links()`, `ieee80211_vif_is_mld()`, `ieee80211_vif_link_active()`, and `for_each_vif_active_link()` define the bitmap behavior.

Channel contexts are created, changed, assigned, unassigned, and switched through `ops->add_chanctx`, `remove_chanctx`, `change_chanctx`, `assign_vif_chanctx`, `unassign_vif_chanctx`, and `switch_vif_chanctx`. `struct ieee80211_chanctx_conf` carries operating/min/AP chandefs, radio index, RX chain counts, radar status, and driver-private storage. Changes are reported with `enum ieee80211_chanctx_change` bitmasks. Drivers must respect RCU access to `bss_conf.chanctx_conf` and wiphy-mutex checks through `link_conf_dereference_*()`.

### Station And MLO Station Flow

`struct ieee80211_sta` is RCU-managed and represents either a non-MLO station or an MLD station. It stores global station address/AID/security/QoS state, per-TID TXQs, station rate table pointer, MLO validity bitmap, `deflink`, RCU `link[]` pointers, optional NMI peer, NAN peer schedule, and driver private data. `struct ieee80211_link_sta` stores per-link address, link id, SMPS, supported rates, HT/VHT/HE/EHT/UHR/S1G capabilities, aggregate limits, NSS, bandwidth, and per-peer TX power.

Driver station callbacks include `sta_add`, `sta_remove`, `sta_state`, `sta_pre_rcu_remove`, `link_sta_rc_update`, `sta_rate_tbl_update`, `sta_statistics`, `link_sta_statistics`, `sta_set_txpwr`, `change_sta_links`, and `sta_set_4addr`. The header emphasizes that `ieee80211_sta` pointers must be protected by RCU or by lifecycle callbacks; after `sta_remove`, drivers must not keep using the pointer unless their own lifetime rules make that safe.

### Power Save, AP Client Buffering, And TXQ Scheduling

The documentation distinguishes hardware-managed station power save from stack-managed power save. Hardware with `IEEE80211_HW_SUPPORTS_PS` can receive `IEEE80211_CONF_PS` changes; devices that cannot send nullfunc frames also use `IEEE80211_HW_PS_NULLFUNC_STACK`; devices that autonomously track AP-client PS state set `IEEE80211_HW_AP_LINK_PS` and notify mac80211 with `ieee80211_sta_ps_transition()`.

For AP client buffering, mac80211 can either feed frames after `allow_buffered_frames()` or ask the driver to release its own buffered frames via `release_buffered_frames()`. Drivers must handle EOSP/MORE_DATA semantics carefully for PS-Poll and U-APSD, call `ieee80211_sta_set_buffered()` for driver-held per-TID frames, and beware that this helper may call back into `set_tim`. Software TX queueing uses `ieee80211_txq` objects per STA/TID plus VIF multicast queues; drivers are expected to dequeue later with APIs outside or after this chunk.

### Key And Crypto Flow

mac80211 invokes `ops->set_key()` with `SET_KEY` or `DISABLE_KEY`. For a successful hardware key install, the driver assigns `key->hw_key_idx`; returning `-EOPNOTSUPP` or `-ENOSPC` allows fallback unless `IEEE80211_HW_SW_CRYPTO_CONTROL` is set, in which case fallback happens only if the driver returns `1`. `DISABLE_KEY` must succeed.

`struct ieee80211_key_conf` holds cipher, flags, key index, link id, IV/ICV lengths, TX PN, key material, and driver-assigned hardware key index. Key flags communicate whether hardware or software should generate IV/MMIC/MMIE, reserve IV/MIC/tailroom, skip management TX encryption in hardware, use RX management-only keys, avoid auto TX activation, or allow SPP A-MSDU. TKIP helpers expose phase-1/phase-2 key derivation and IV writing. RX sequence get/set APIs are only valid when no RX processing can happen concurrently and when mac80211, not the device, owns IV checking.

### Beacon, CSA, And Template Flow

Drivers that implement beaconing obtain templates from `ieee80211_beacon_get_template()` or `ieee80211_beacon_get_tim()`. Hardware/firmware-generated beacons use templates plus mutable offsets; host-generated beacons should call the beacon getter once before each beacon is needed and free returned skbs. EMA multiple-BSSID beacons can be retrieved by index or as a list that must be freed with `ieee80211_beacon_free_ema_list()`.

CSA and color-change flows are counter-driven. Drivers using generated beacons get countdown updates implicitly; hardware-generated beacons must call `ieee80211_beacon_update_cntdwn()` after each beacon TX or use `ieee80211_beacon_set_cntdwn()` for device-owned counters, but the two modes must not be mixed. When the countdown reaches the required point, drivers call `ieee80211_csa_finish()` or `ieee80211_color_change_finish()`.

### Callback Table Flow

`struct ieee80211_ops` encodes most mac80211-to-driver control flow. The documentation preceding the struct gives context and sleepability requirements: many configuration callbacks may sleep, while event callbacks, buffered-frame release/preparation, and some address notifications are atomic. Several callbacks have paired completion requirements, such as `remain_on_channel()` requiring `ieee80211_ready_on_channel()` and later `ieee80211_remain_on_channel_expired()` outside this chunk, NAN deferred schedule changes requiring `ieee80211_nan_sched_update_done()` outside this chunk, and `channel_switch_beacon()` requiring CSA completion notification.

## State And Data Structures

- `struct ieee80211_hw`: central driver-visible hardware descriptor. State includes global `conf`, `wiphy`, driver `priv`, hardware flags bitmap, private-area sizes for VIF/STA/channel/TXQ objects, queue counts, retry/aggregation limits, radiotap metadata, netdev features, U-APSD settings, NAN function limit, TX pacing/airtime settings, MTU, and TX power levels.
- `struct ieee80211_vif`: per-interface object with interface type, `cfg`, default `bss_conf`, per-link RCU BSS conf pointers, MLO link bitmaps, TTLM state, local address, P2P flag, hardware queues, multicast/management TXQs, netdev/offload flags, optional debugfs dir, registration booleans, and driver private storage.
- `struct ieee80211_bss_conf`: mutable per-BSS/per-link state including BSSID/address/link id, HE/TWT/UORA/ERP/QoS/hidden SSID/TX power/basic-rate configuration, channel request, CQM thresholds, P2P NoA, keepalive, FTM responder, MBSSID/EMA state, HE operation/color/OBSS PD, FILS/unsolicited probe response, TPE, EHT/UHR support, CSA/color change state, LDPC/beamforming capability booleans, BSS parameter change counters, and RCU channel context pointer.
- `struct ieee80211_vif_cfg`: interface-level association, IBSS, PS, AID, EML/MLD capability, ARP filter addresses, SSID, S1G/idle state, AP address, and protected NAN schedule config.
- `struct ieee80211_sta` and `struct ieee80211_link_sta`: station and link-station state. `sta` owns lifecycle/global state and MLO link pointers; `link_sta` owns per-link capabilities/rates/bandwidth/NSS/SMPS/TX power. Access is RCU or wiphy-mutex constrained depending on helper.
- `struct ieee80211_tx_info`: overloaded `skb->cb` TX area. It carries common flags and bitfields plus mutually exclusive control, ACK, status, rate-driver-data, and driver-data overlays. The struct layout is enforced by `BUILD_BUG_ON()` in `ieee80211_tx_info_clear_status()`.
- `struct ieee80211_rx_status`: `skb->cb` RX area with timestamp, device timestamp, A-MPDU ref, flags, frequency with optional 500 kHz offset, encoding/bandwidth, HE/EHT/UHR details, rate/NSS, signal/chain data, and MLO link metadata.
- `struct ieee80211_key_conf` and `struct ieee80211_key_seq`: driver-visible key upload state and per-cipher replay/PN sequence storage. `key_conf.key[]` is flexible-array key material.
- `struct ieee80211_chanctx_conf`: driver-visible channel context with chandefs, radio index, RX chain counts, radar status, and flexible-array private storage.
- `struct ieee80211_txq`: driver-visible intermediate software TX queue descriptor with owning VIF, optional STA, TID, AC, and private storage.
- `struct ieee80211_ops`: callback state machine contract rather than mutable state, but the callback selection and return values shape the entire driver's behavior.

## Dependencies

- Kernel networking and wireless headers: `<linux/skbuff.h>`, `<linux/ieee80211.h>`, `<net/cfg80211.h>`, `<net/codel.h>`, and `<net/ieee80211_radiotap.h>` provide `sk_buff`, 802.11 constants, `wiphy`, `cfg80211_chan_def`, `rate_info`, station capability structures, radiotap structs, scan/PMSR/NAN/TID config types, and queue timing types.
- Generic kernel helpers: `<linux/bug.h>`, `<linux/kernel.h>`, `<linux/if_ether.h>`, `<linux/lockdep.h>`, and `<linux/unaligned.h>` provide `BIT`, `BIT_ULL`, `WARN_ON`, `BUILD_BUG_ON`, `ETH_ALEN`, lockdep checks, endian/unaligned access, and fixed-width types.
- RCU and locking contracts: many pointers are annotated `__rcu`; helper macros use `rcu_dereference_check()` and `rcu_dereference_protected()` with wiphy/STA lockdep predicates. Datapath drivers must combine these rules with their own spinlock/NAPI/IRQ contexts.
- cfg80211/nl80211 enums and structures: interface types, bands, TX power settings, channel widths, HE/EHT/UHR capability structures, SAR, PMSR, NAN, TID config, HW timestamp config, and TC/offload types are external to this header.
- Optional build features: `CONFIG_PM` adds suspend/resume/wakeup ops; `CONFIG_MAC80211_DEBUGFS` adds debugfs dirs/callbacks; `CONFIG_NL80211_TESTMODE` adds testmode callbacks; `CONFIG_MAC80211_LEDS` selects real LED trigger names; `CONFIG_IPV6` adds IPv6 address-change callback; `CONFIG_MAC80211_MESH` controls mesh detection behavior.
- Later mac80211 declarations: this range references functions documented later in the file, including TXQ dequeue/schedule helpers, active interface iteration variants, remain-on-channel completion helpers, BA/session helpers, NAN completion helpers, and MLO active-link APIs.

## Risks And Edge Cases

- Context rules are easy to violate. The header explicitly restricts hard IRQ callers to `_irqsafe` RX/TX status APIs and forbids mixing IRQ-safe and non-IRQ-safe variants for a single hardware instance. It also forbids concurrent RX and TX status paths in several combinations.
- `skb->cb` overlay use is fragile. `struct ieee80211_tx_info` and `struct ieee80211_rx_status` share `skb->cb` storage by convention, and TX info overlays driver data, control data, ACK data, and status data. Drivers must not assume one view survives transitions such as `ieee80211_tx_info_clear_status()`.
- RCU and MLO pointer lifetime require care. `vif->link_conf[]`, `bss_conf.chanctx_conf`, `sta->rates`, `sta->link[]`, and `sta->nmi` are RCU-managed. Iterating links via helpers requires the correct RCU or wiphy/STA lock context, and stale link pointers are a high-risk failure mode during link add/remove.
- Many bitfields encode sentinel values. `valid_links == 0` means non-MLO; link id `0` is the non-MLO link; `IEEE80211_LINK_UNSPECIFIED == 0xf` is packed into TX control MLO bits; negative rate indexes mean invalid rates; key `link_id == -1` is meaningful for pairwise/non-MLO cases.
- Several flags imply callback support or driver behavior. Examples include `IEEE80211_HW_HAS_RATE_CONTROL` requiring rate/control callbacks, `IEEE80211_HW_SUPPORTS_TX_FRAG` requiring `set_frag_threshold`, `IEEE80211_HW_AP_LINK_PS` requiring PS transition reporting, and `IEEE80211_HW_SUPPORTS_CONC_MON_RX_DECAP` requiring both decapped frames and monitor-only raw frames.
- Crypto fallback behavior changes under `IEEE80211_HW_SW_CRYPTO_CONTROL`. Returning the wrong value from `set_key()` can silently disable expected software fallback or upload a key without a valid `hw_key_idx`.
- Power-save client buffering has EOSP/MORE_DATA races. Drivers that buffer frames or reorder across TIDs must explicitly manage `IEEE80211_TX_STATUS_EOSP`, QoS EOSP, and more-data bits, and may need `ieee80211_sta_block_awake()` outside this chunk to avoid frames already queued in hardware escaping ordering assumptions.
- Beacon countdown APIs are mutually exclusive in practice. Mixing `ieee80211_beacon_update_cntdwn()` with `ieee80211_beacon_set_cntdwn()` can race the counter, and failing to call CSA/color finish helpers leaves mac80211 state stuck during channel/color changes.
- Hardware timestamping is explicitly not fully restored by mac80211 reset paths for `set_hw_timestamp`; drivers must preserve or reapply this themselves.
- Header documentation contains some stale-looking references and naming mismatches visible in this chunk, such as mentions of `BSS_CHANGED_DTIM` in comments where the enum has `BSS_CHANGED_BEACON_INFO`, and AP-link PS docs referencing `ieee80211_start_ps()/ieee8021_end_ps()` names that are not declared in this range. These need cross-checking against implementation/later declarations before treating them as API names.
- The chunk boundary cuts off the active interface iteration API documentation, so line 6413 leaves a dangling reference to `ieee80211_iterate_active_interfaces_atomic`.

## Unresolved Cross-Chunk References

- Lines after 6413 complete `ieee80211_iterate_active_interfaces`, add atomic iteration variants, station/key/channel-context iteration helpers, workqueue helpers, aggregation/session APIs, station lookup/block/eosp/airtime APIs, rate-control APIs, MU/RSSI/timestamp/WoWLAN helpers, TXQ dequeue/scheduling APIs, NAN notifications, airtime calculation, FILS/unsolicited probe response templates, MLO active-link APIs, RX OMI bandwidth helpers, emulated channel-context helpers, NAN started checks, and TX encryption helper declarations.
- `struct ieee80211_ops` references completion helpers whose declarations are outside this chunk, including `ieee80211_ready_on_channel()`, `ieee80211_remain_on_channel_expired()`, `ieee80211_nan_func_terminated()`, `ieee80211_nan_sched_update_done()`, `ieee80211_sta_eosp()`, and later TXQ scheduling helpers.
- Most implementation lives outside this header in mac80211 source files. This chunk states locking/context/ownership contracts but does not show enforcement logic for registration, callback invocation order, RX/TX processing, key install fallback, queue stop/wake semantics, scan completion, or interface iteration.
- External type definitions from cfg80211, nl80211, radiotap, and other Linux headers are required to fully understand fields such as `cfg80211_chan_def`, `cfg80211_bss`, `cfg80211_nan_conf`, `cfg80211_tid_config`, `cfg80211_set_hw_timestamp`, `rate_info`, `station_info`, `link_station_info`, and HE/EHT/UHR capability structs.
- MLO/TTLM semantics depend on later functions such as `ieee80211_set_active_links()` and `ieee80211_send_teardown_neg_ttlm()`, not visible in this line range.
- Rate-control registration and helper semantics are only partially visible through TX rate structures and `struct ieee80211_ops`; the full `rate_control_ops` section starts after this chunk.

## Research Notes

The key mental model for this chunk is that `mac80211.h` is both ABI-like documentation for low-level wireless drivers and a set of shared data layouts. Drivers do not own most of these objects outright; they receive pointers under callback-specific lifetime, locking, and RCU rules, add private data through flexible arrays sized in `struct ieee80211_hw`, and report asynchronous hardware events back through narrowly constrained helper functions.

For compiler or static-analysis work, the highest-value structures are `struct ieee80211_ops`, `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_bss_conf`, `struct ieee80211_sta`, `struct ieee80211_tx_info`, and `struct ieee80211_rx_status`. The highest-risk analysis areas are callback context annotations embedded in comments, `skb->cb` type punning, flexible-array private data, RCU-protected MLO link arrays, bitfield/sentinel encodings, and APIs whose required paired callbacks are declared beyond this chunk.
