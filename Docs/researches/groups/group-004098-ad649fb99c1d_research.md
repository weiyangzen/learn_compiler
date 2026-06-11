## `sources/bpf-next/net/mac80211/util.c`
- Purpose: large mac80211 utility layer covering frame parsing/building, queue stop/wake state, interface/station iteration, workqueue gating, WMM defaults, scan/probe IE construction, channel-definition parsing/building, suspend/resume reconfiguration, DFS/radar handling, P2P NoA/DTIM helpers, and assorted capability/connection helpers.
- Important symbols: `mac80211_wiphy_privid`; `wiphy_to_ieee80211_hw()`; duration helpers `ieee80211_frame_duration()`, `ieee80211_generic_frame_duration()`, `ieee80211_rts_duration()`, `ieee80211_ctstoself_duration()`; queue control family `__ieee80211_stop_queue()`, `__ieee80211_wake_queue()`, `ieee80211_add_pending_skb[s]()`; iterator APIs `ieee80211_iterate_*`; management builders `ieee80211_send_auth()`, `ieee80211_send_deauth_disassoc()`, `ieee80211_build_probe_req()`; capability IE emitters/parsers for HT/VHT/HE/EHT/UHR and chandef conversion helpers; `ieee80211_reconfig()` as the central restart/resume path.
- Dependencies: heavily tied to `ieee80211_i.h` internals, driver wrappers from `driver-ops.h`, rate/WME/WEP helpers, cfg80211/wiphy APIs, skb primitives, tasklets/workqueues, RCU/locking, and per-station/per-link state.
- Integration role: this is the glue between cfg80211/mac80211 core state and low-level drivers. Drivers call exported helpers for durations, queue waking, interface/station iteration, RSSI, RX timestamping, disconnect/restart handling, and capability/chandef helpers; core paths use it to rebuild state after reset/suspend and to synthesize management/probe content.
- Risks: concurrency is the main hazard here because queue-stop logic deliberately drops and reacquires `queue_stop_reason_lock`, mixes tasklets with RCU and BH disabling, and walks mutable interface/station lists. Frame/IE builders depend on correct tailroom accounting and spec-specific width/capability downgrades; mistakes can produce malformed management frames or invalid chandefs. Reconfig flow is failure-prone because partial driver add/start success requires careful rollback.
- Study notes: mentally split the file into subsystems instead of reading top-to-bottom: frame duration/parsing, TX queue orchestration, interface/station iteration, workqueue gating, WMM defaults, management/probe IE builders, restart/reconfig, chandef/capability conversion, DFS/P2P timing helpers. `ieee80211_reconfig()` is the most important control-flow hub.

## `sources/bpf-next/net/mac80211/vht.c`
- Purpose: VHT capability negotiation and runtime bandwidth/NSS management, with extensions into HE/EHT-derived RX bandwidth decisions.
- Important symbols: `ieee80211_apply_vhtcap_overrides()` applies station-side user masks; `ieee80211_vht_cap_ie_to_sta_vht_cap()` derives peer-effective VHT caps and AMSDU limit; `__ieee80211_sta_cap_rx_bw()`, `_ieee80211_sta_cap_rx_bw()`, `_ieee80211_sta_cur_vht_bw()` compute effective RX/TX bandwidth constraints; `ieee80211_sta_init_nss()` derives NSS from HT/VHT/HE/EHT caps; `__ieee80211_vht_handle_opmode()` processes VHT opmode notifications; `ieee80211_process_mu_groups()` and `ieee80211_update_mu_groups()` maintain MU-MIMO group state.
- Dependencies: uses `ieee80211_i.h` station/link structures, rate control (`rate_control_rate_update()`), channel helpers from util-side code, cfg80211 notifications, and VHT/HE/EHT bitfield definitions from kernel wireless headers.
- Integration role: sits on the association and runtime adaptation path. It translates advertised VHT IEs into `link_sta` state, informs rate control of NSS/BW changes, updates channel constraints, and emits cfg80211 opmode notifications upward.
- Risks: capability intersection logic is subtle; bugs here can overstate peer bandwidth/NSS, causing bad rate selection or invalid chanctx decisions. The file also mixes legacy VHT rules with HE/EHT bandwidth derivation, so cross-generation assumptions deserve scrutiny.
- Study notes: trace three flows: association-time cap parse, steady-state bandwidth computation, and opmode notification handling. The file is named VHT but current logic is really “peer bandwidth capability policy,” including HE/EHT fallbacks.

## `sources/bpf-next/net/mac80211/wbrf.c`
- Purpose: integrates WLAN channel usage with AMD ACPI WBRF band-exclusion producer support.
- Important symbols: `ieee80211_check_wbrf_support()` probes support from the parent device; `get_chan_freq_boundary()` converts center frequency plus width into Hz boundaries; `get_ranges_from_chandef()` maps a `cfg80211_chan_def` into one or two exclusion ranges; `ieee80211_add_wbrf()`/`ieee80211_remove_wbrf()` push add/remove records to ACPI.
- Dependencies: ACPI AMD WBRF API (`acpi_amd_wbrf_*`), cfg80211 chandef width helpers, `ieee80211_local`.
- Integration role: very small platform hook used when channel contexts change so firmware/platform band-exclusion coordination can be updated from WLAN state.
- Risks: correctness depends on width interpretation and center-frequency handling, especially `80P80` dual-range cases. There is no visible error handling around `acpi_amd_wbrf_add_remove()`.
- Study notes: this file is intentionally narrow; understand it as a side-effect bridge from cfg80211 channel definitions to platform frequency-range records.

## `sources/bpf-next/net/mac80211/wep.c`
- Purpose: software WEP encrypt/decrypt path for mac80211 TX/RX, including IV handling and CRC/ICV processing.
- Important symbols: `ieee80211_wep_init()` seeds IV; `ieee80211_wep_weak_iv()` and `ieee80211_wep_get_iv()` avoid known RC4 weak IV patterns; `ieee80211_wep_add_iv()`/`ieee80211_wep_remove_iv()` manipulate skb layout; `ieee80211_wep_encrypt_data()`/`ieee80211_wep_decrypt_data()` do RC4 plus CRC32 ICV; `ieee80211_crypto_wep_encrypt()`/`ieee80211_crypto_wep_decrypt()` integrate with mac80211 handler chains.
- Dependencies: `wep.h`, `ieee80211_i.h`, skb helpers, CRC32, ARC4 context, TX/RX status flags and key state.
- Integration role: used when hardware does not fully offload WEP or only requests IV space generation. It also supports protected shared-key authentication frames, as seen from util.c.
- Risks: WEP is inherently insecure; this code only implements compatibility. skb headroom/tailroom assumptions are strict, and the receive path must correctly honor driver flags like `RX_FLAG_DECRYPTED`, `IV_STRIPPED`, and `ICV_STRIPPED` to avoid double-processing or malformed frames.
- Study notes: focus on the layout transformation around header/IV/ICV, then on the hardware-offload branches. The “weak IV skip” logic is the only protocol-specific mitigation beyond basic WEP framing.

## `sources/bpf-next/net/mac80211/wep.h`
- Purpose: declares the software WEP helpers used by mac80211 TX/RX and by callers that need raw WEP data transforms.
- Important symbols: public entry points `ieee80211_wep_init()`, `ieee80211_wep_encrypt_data()`, `ieee80211_wep_encrypt()`, `ieee80211_wep_decrypt_data()`, `ieee80211_crypto_wep_decrypt()`, `ieee80211_crypto_wep_encrypt()`.
- Dependencies: `ieee80211_i.h`, `key.h`, `skbuff` and kernel types; exposes `arc4_ctx`-based APIs.
- Integration role: thin interface between the WEP implementation and the rest of mac80211, especially TX/RX handler chains and authentication management code.
- Risks: no decryption wrapper for arbitrary skb is exported here, only the RX handler; callers should use the right entry point for data vs skb paths.
- Study notes: the header shows the intended boundary: raw RC4/ICV primitives plus full handler-chain hooks.

## `sources/bpf-next/net/mac80211/wme.c`
- Purpose: WME/802.11e queue selection and QoS header population for outbound traffic.
- Important symbols: `ieee802_1d_to_ac[]` default user-priority to access-category mapping; `wme_downgrade_ac()` and `ieee80211_downgrade_queue()` enforce ACM downgrades and reserved-TID remapping; `ieee80211_select_queue_80211()` classifies already-formed 802.11 frames; `ieee80211_select_queue()` classifies Ethernet-originated frames via cfg80211 QoS mapping; `ieee80211_set_qos_hdr()` writes TID/Ack policy/mesh QoS bits.
- Dependencies: skb priority/hash handling, cfg80211 QoS classification, `ieee80211_i.h` station/interface state, mesh-specific QoS semantics.
- Integration role: sits early in TX path to decide AC/TID placement and later in frame construction to stamp the QoS control field consistently with per-interface no-ack and mesh rules.
- Risks: subtle policy issues around ACM downgrades, reserved TID handling, and injected frames. Priority rewriting affects aggregation and admission-control behavior, so misclassification can create performance or interoperability issues.
- Study notes: read it as two stages: classify packet priority, then serialize that priority into QoS header bits. Mesh and control-port special cases are the notable branches.

## `sources/bpf-next/net/mac80211/wme.h`
- Purpose: exposes queue selection and QoS-header helpers for the rest of mac80211.
- Important symbols: `ieee80211_select_queue_80211()`, `ieee80211_select_queue()`, `ieee80211_set_qos_hdr()`.
- Dependencies: `ieee80211_i.h`, skb/netdevice definitions.
- Integration role: narrow interface for TX classification logic; implementation details remain in `wme.c`.
- Risks: none in the header itself beyond the implicit contract that callers pass fully formed 802.11 headers to `_80211()` and Ethernet frames to the generic selector.
- Study notes: useful for locating where TX AC/TID assignment enters the stack.

## `sources/bpf-next/net/mac80211/wpa.c`
- Purpose: software cryptographic framing for TKIP, CCMP, GCMP, BIP-CMAC, and BIP-GMAC, plus Michael MIC handling.
- Important symbols: `ieee80211_tx_h_michael_mic_add()` / `ieee80211_rx_h_michael_mic_verify()` for TKIP MIC handling; `ieee80211_crypto_tkip_encrypt()` / `_decrypt()`; `ieee80211_crypto_ccmp_encrypt()` / `_decrypt()` with `ccmp_special_blocks()` and PN helpers; `ieee80211_crypto_gcmp_encrypt()` / `_decrypt()` with analogous GCM helpers; `ieee80211_crypto_aes_cmac_encrypt()` / `_decrypt()` and `ieee80211_crypto_aes_gmac_encrypt()` / `_decrypt()` for management frame protection.
- Dependencies: `tkip.h`, `aes_ccm.h`, `aes_gcm.h`, `aes_cmac.h`, `aes_gmac.h`, kernel crypto APIs, `ieee80211_i.h`, RX/TX status flags, per-key replay counters/PN state.
- Integration role: core software fallback and partial-offload support for WPA-era ciphers. It manages IV/MMIE insertion, PN increment/replay protection, MIC verification, and protected-frame header rewriting around driver offload capabilities.
- Risks: this file is security-critical. Correct use of `RX_FLAG_*`/`KEY_FLAG_*` offload flags, PN comparison, AAD construction, and skb layout transforms is essential. Some paths allocate memory in RX (`kmalloc` for GMAC MIC buffer), so failure handling matters under pressure.
- Study notes: organize by cipher family rather than file order. The recurring pattern is: reserve header/tail space, populate IV/PN/MMIE, optionally do software crypto, then strip/validate on RX. Compare CCMP and GCMP side-by-side to see the shared framing model.

## `sources/bpf-next/net/mac80211/wpa.h`
- Purpose: header for the WPA/TKIP/CCMP/GCMP/BIP handler entry points used by mac80211.
- Important symbols: declarations for Michael MIC hooks, TKIP/CCMP/GCMP encrypt/decrypt handlers, and AES-CMAC/AES-GMAC management protection handlers.
- Dependencies: `ieee80211_i.h`, skb/types.
- Integration role: defines the cryptographic handler surface consumed by TX/RX processing stages elsewhere in mac80211.
- Risks: the header exposes only high-level handler APIs; correct mic length selection for CCMP/CMAC variants is a caller responsibility.
- Study notes: helpful for mapping which cipher families have dedicated per-packet handlers versus shared helper internals hidden in `wpa.c`.

## `sources/bpf-next/net/mac802154/Kconfig`
- Purpose: build-time configuration for the SoftMAC IEEE 802.15.4 stack.
- Important symbols/configuration: `config MAC802154` is a tristate depending on `IEEE802154`; it selects CRC-CCITT and crypto pieces `CRYPTO`, `CRYPTO_AUTHENC`, `CRYPTO_CCM`, `CRYPTO_CTR`, `CRYPTO_AES`.
- Dependencies: Kconfig ties this subsystem to the generic 802.15.4 layer and required crypto backends.
- Integration role: enables compilation of the `net/mac802154` module/object set and ensures low-level security dependencies are present.
- Risks: help text explicitly says feature completeness/certification is limited; from a research standpoint that signals implementation maturity caveats.
- Study notes: the crypto selects are a good hint that link-layer security is implemented in software and is not optional for this stack.

## `sources/bpf-next/net/mac802154/Makefile`
- Purpose: object composition for the mac802154 subsystem.
- Important symbols/configuration: `obj-$(CONFIG_MAC802154) += mac802154.o`; composite object list includes `main.o rx.o tx.o mac_cmd.o mib.o iface.o llsec.o util.o cfg.o scan.o trace.o`; `CFLAGS_trace.o := -I$(src)` adjusts include path for generated/trace content.
- Dependencies: gated entirely by `CONFIG_MAC802154`.
- Integration role: shows the subsystem decomposition and that `cfg.o`, `iface.o`, and `llsec.o` are first-class pieces of the stack.
- Risks: none in logic, but the object list is useful for identifying unseen neighboring files that these visible files likely collaborate with.
- Study notes: treat this as the module map for the 802.15.4 subset.

## `sources/bpf-next/net/mac802154/cfg.c`
- Purpose: cfg802154 operation table and implementations for interface management, PHY parameter updates, suspend/resume, scan/beacon control, association/disassociation, and optional LLSEC netlink hooks.
- Important symbols: deprecated and modern iface add/remove wrappers; PM hooks `ieee802154_suspend()` / `ieee802154_resume()`; setters for channel/CCA/ED/tx power/PAN/addresses/backoff/LBT/ACK defaults; scan/beacon entry points; association flow `mac802154_associate()` and disassociation helpers; conditional LLSEC table/CRUD operations under `CONFIG_IEEE802154_NL802154_EXPERIMENTAL`; exported `mac802154_config_ops`.
- Dependencies: cfg802154 APIs, RTNL, local internals from `ieee802154_i.h`, driver wrappers from `driver-ops.h`, and security helpers from `llsec`.
- Integration role: this is the userspace control-plane bridge. cfg802154 invokes these hooks in response to netlink/WPAN operations, and they update software state and/or program hardware through `drv_*` wrappers.
- Risks: association/disassociation modifies hardware filters mid-flow to avoid dropping replies; failures require rollback. Many setters just mutate `wpan_dev` state if hardware lacks certain offloads, so behavior depends on later transmit/receive paths honoring software state.
- Study notes: read `mac802154_config_ops` first to understand the public surface, then inspect the nontrivial flows: suspend/resume, association, and experimental LLSEC locking.

## `sources/bpf-next/net/mac802154/cfg.h`
- Purpose: exposes the cfg802154 ops table for subsystem registration.
- Important symbols: `extern const struct cfg802154_ops mac802154_config_ops;`
- Dependencies: cfg802154 type definitions.
- Integration role: single-symbol header wiring `cfg.c` into the rest of mac802154.
- Risks: none.
- Study notes: minimal header; the real behavior is entirely in `cfg.c`.

## `sources/bpf-next/net/mac802154/driver-ops.h`
- Purpose: inline wrappers around `ieee802154_ops`, adding tracing, capability checks, setup sequencing, and common policy for starting/stopping hardware.
- Important symbols: `drv_xmit_async()`/`drv_xmit_sync()`; address filter setters `drv_set_pan_id()`, `drv_set_extended_addr()`, `drv_set_short_addr()`, `drv_set_pan_coord()`; mode setters `drv_set_promiscuous_mode()`, `drv_set_channel()`, `drv_set_tx_power()`, `drv_set_cca_mode()`, `drv_set_lbt_mode()`, `drv_set_cca_ed_level()`, `drv_set_csma_params()`, `drv_set_max_frame_retries()`; lifecycle helpers `drv_start()` and `drv_stop()`.
- Dependencies: `ieee802154_i.h`, trace hooks from `trace.h`, `rtnetlink.h`, hardware capability flags in `ieee802154_hw`.
- Integration role: centralizes all driver callback invocation so higher layers use a uniform contract with `might_sleep()`, tracing, and fallback/error behavior. `drv_start()` is especially important because it pre-programs filters and filtering mode before calling `ops->start()`.
- Risks: `drv_start()` embeds policy about filtering-level fallback to promiscuous/software filtering; driver-specific hardware may need different sequencing, and the file comments note this as a TODO. Wrappers often `WARN_ON` then return `-EOPNOTSUPP`, so callers must be robust.
- Study notes: treat this as the HAL shim. If behavior seems surprising in cfg/iface code, check here first because policy is often hidden in the wrapper.

## `sources/bpf-next/net/mac802154/ieee802154_i.h`
- Purpose: main internal header defining mac802154 core state, interface state, ongoing-operation flags, conversion helpers, and internal function prototypes.
- Important symbols: `struct ieee802154_local` with hardware handle, interface list, workqueues, scan/beacon/association state, tasklet/skb queue, suspend/start flags, and sync TX bookkeeping; `struct ieee802154_sub_if_data` with `wpan_dev`, filtering policy, state bits, and LLSEC context; enums `ieee802154_ongoing` and `ieee802154_sdata_state_bits`; conversions `hw_to_local()`, `IEEE802154_DEV_TO_SUB_IF()`, `IEEE802154_WPAN_DEV_TO_SUB_IF()`; helpers `ieee802154_sdata_running()`, `ieee802154_get_mac_cmd()`.
- Dependencies: cfg802154/mac802154/nl802154 public headers, LLSEC internals, tasklets/workqueues/hrtimers.
- Integration role: shared contract for all mac802154 implementation files. It shows how the subsystem tracks one PHY with multiple logical interfaces plus serialized management operations.
- Risks: the state model is concurrency-heavy: RTNL, `iflist_mtx`, RCU, tasklets, workqueues, and `ongoing` bit flags all coexist. Misunderstanding which protection regime applies to which field is the main maintenance hazard.
- Study notes: this header is the best orientation document for the 802.15.4 half of the manifest. Map fields to the operation families in `cfg.c` and `iface.c`.

## `sources/bpf-next/net/mac802154/iface.c`
- Purpose: network-interface lifecycle and dataplane glue for mac802154, including netdev setup, address/header operations, open/close policy, MAC parameter consistency checks, and interface registration/removal.
- Important symbols: `mac802154_wpan_update_llsec()` syncs PAN/address state into LLSEC; ioctl/MAC address handlers `mac802154_wpan_ioctl()` and `mac802154_wpan_mac_addr()`; `ieee802154_setup_hw()` programs hardware defaults from `wpan_dev`; open/close paths `mac802154_wpan_open()` / `mac802154_slave_close()`; concurrency checker `ieee802154_check_concurrent_iface()`; header builders `ieee802154_header_create()` and `mac802154_header_create()` plus parse helper; netdev ops tables for WPAN vs monitor; `ieee802154_if_add()` / `ieee802154_if_remove()` / `ieee802154_remove_interfaces()`; netdev rename notifier.
- Dependencies: netdevice core, cfg802154/wpan APIs, `ieee802154_i.h`, `driver-ops.h`, LLSEC helpers, 802.15.4 header encode/decode helpers.
- Integration role: this is where logical WPAN interfaces become Linux netdevices and where per-interface software state is reconciled with shared-PHY hardware constraints. It also forms outgoing MAC headers for socket-originated traffic.
- Risks: shared-PHY concurrency policy is strict: multiple active non-monitor interfaces are rejected, and hardware-backed MAC settings must match across active interfaces. Header creation mixes LLSEC policy, address-mode selection, and payload-length validation, so malformed control blocks or address settings can fail transmission early.
- Study notes: follow the lifecycle in order: `ieee802154_if_add()` -> `ieee802154_setup_sdata()` -> `mac802154_wpan_open()` -> `ieee802154_setup_hw()`/`drv_start()`. The two header-create functions serve different call sites: WPAN-specific header ops versus generic `hard_header` for datagram sockets.
