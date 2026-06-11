## `sources/bpf-next/drivers/net/wireless/ath/carl9170/rx.c`
- Purpose: RX-side parser for CARL9170 USB traffic. It demultiplexes firmware command/event responses vs. 802.11 data, reconstructs streamed/A-MPDU RX frames, derives `ieee80211_rx_status`, and hands packets to mac80211.
- Important symbols: `carl9170_handle_command_response()`, `carl9170_rx_untie_data()`, `carl9170_rx_stream()`, `carl9170_rx_mac_status()`, `carl9170_rx_phy_status()`, `carl9170_ps_beacon()`, `carl9170_ba_check()`. `carl9170_check_sequence()` guards monotonic firmware response sequencing and restarts on gaps.
- Dependencies/config: Linux USB/mac80211 APIs, `ath_is_mybeacon()` from shared ATH code, CARL9170 firmware protocol structs/macros from local headers, optional `CONFIG_CARL9170_WPC` GPIO/WPS handling.
- Integration role: This is the driver’s RX choke point. `usb.c` feeds raw URB payloads here; `tx.c` relies on RX-side BA sniffing to synthesize BAR acks; power-save state and beacon refresh behavior are updated from RX traps/beacons.
- Risks: Many restart-on-corruption paths (`CARL9170_RR_*`), clipped stream recovery state (`rx_failover_missing`), mixed locking/RCU paths, and `BUG()` on impossible modulation/MPDU tags. RX status for middle/last A-MPDU subframes reuses cached PLCP from the first subframe, so debugging per-frame PHY discrepancies needs that in mind.
- Study notes: The `0xffff` x6 marker is the command-stream discriminator. `carl9170_rx_copy_data()` deliberately adjusts skb headroom for QoS/A4 alignment quirks before calling `ieee80211_rx()`.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/tx.c`
- Purpose: TX-side queueing, rate setup, device memory accounting, AMPDU scheduling, BAR tracking, beacon upload, and TX status reconciliation for CARL9170.
- Important symbols: `carl9170_tx_prepare()`, `carl9170_tx_apply_rateset()`, `carl9170_tx_physet()`, `carl9170_tx_ampdu()`, `carl9170_tx_status()`, `carl9170_tx_process_status()`, `carl9170_update_beacon()`. `carl9170_tx_info` refcounting bridges USB completion and mac80211 status delivery.
- Dependencies/config: mac80211 rate control/AMPDU APIs, CARL9170 TX descriptor layout from `wlan.h`, firmware memory geometry from `ar->fw.*`, USB upload path via `carl9170_usb_tx()`.
- Integration role: Central producer for USB TX. Frames are wrapped in CARL9170 superframes, placed on pending queues, uploaded by `usb.c`, and completed later from firmware TX status traps or error fallback. Beacon programming also writes directly into firmware memory/registers.
- Risks: Heavy coupling between queue mapping and hardware quirks; `__carl9170_get_queue()` forces all traffic to one AC when HT is enabled to avoid freezes. Device memory cookies prevent double-free but comments note a race. Beacon upload has an explicit out-of-bounds access warning when comparing trailing partial words. Many timeout paths escalate to device restart.
- Study notes: BAR success is inferred indirectly by RX-side BA matching, not hardware status. AMPDU bookkeeping uses bitmap/sequence window state per TID and only marks final frames with immediate BA aggregation summaries.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/usb.c`
- Purpose: USB transport/frontend for CARL9170. Handles probe, firmware loading, URB lifecycle, command transport, RX/TX submission/completion, restart/reset, suspend/resume, and disconnect teardown.
- Important symbols: `carl9170_usb_probe()`, `carl9170_usb_load_firmware()`, `carl9170_usb_tx()`, `carl9170_exec_cmd()`, `__carl9170_exec_cmd()`, `carl9170_usb_rx_complete()`, `carl9170_usb_tasklet()`, `carl9170_usb_restart()`.
- Dependencies/config: Linux USB core, firmware loader, mac80211 work/tasklet helpers, CARL9170 command protocol, device state machine macros like `IS_STARTED()`/`IS_INITIALIZED()`.
- Integration role: Owns endpoint discovery and all URB anchors. RX bulk/IRQ completions feed `rx.c`; TX data completions and command completions feed `tx.c` and command waiters. Firmware boot completion is signaled via `CARL9170_RSP_BOOT` handled in `rx.c`.
- Risks: Multi-anchor state is subtle (`tx_wait`, `tx_anch`, `tx_cmd`, `tx_err`, `rx_pool`, `rx_work`, `rx_anch`). Several failure paths defer cleanup to tasklets because status handlers are not IRQ-safe. Restart logic intentionally disables sequence checking during recovery. Timeouts on synchronous commands trigger device restart.
- Study notes: Endpoint 4 may be bulk or interrupt depending on USB speed, so probe records `usb_ep_cmd_is_bulk`. RX processing is deliberately deferred out of hardirq into a tasklet-backed shadow URB pool.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/version.h`
- Purpose: Shared firmware version stamp header.
- Important symbols: `CARL9170FW_VERSION_YEAR`, `MONTH`, `DAY`, `GIT`.
- Dependencies/config: Pure preprocessor metadata; no runtime logic.
- Integration role: ABI/build identity between driver/firmware components that include the shared header.
- Risks: Static version constants can drift from actual firmware contents if not updated consistently.
- Study notes: `GIT` is a string (`"1.9.9"`), the date fields are numeric macros.

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/wlan.h`
- Purpose: Shared wire-format and bitfield definitions for CARL9170 RX/TX descriptors and PHY/MAC flags.
- Important symbols: RX rate/error/modulation constants, TX MAC/PHY bit masks, `_carl9170_tx_superframe`, `ar9170_rx_head`, `ar9170_rx_phystatus`, `ar9170_rx_macstatus`, `ar9170_get_decrypt_type()`, `enum ar9170_txq`.
- Dependencies/config: Includes `fwcmd.h`; under `__CARL9170FW__` exposes firmware-side packed bitfield structs, otherwise driver-side packed raw layouts.
- Integration role: This is the binary contract between host driver and device firmware. `rx.c` and `tx.c` parse/fill these layouts directly and assert sizes with `BUILD_BUG_ON`.
- Risks: Packed structs, bitfield layouts, and endian-sensitive masks are ABI-critical. There appears to be a suspicious macro reference `AR9170_TX_PHY_BW_SHIFT` while nearby code uses `_S`; if real, consumers must rely on matching external definitions. Queue mapping comments document severe hardware limitations around QoS vs AMPDU.
- Study notes: The file separates “pretty” firmware-side structs from raw host-side `_...` structs. Descriptor sizes (`CARL9170_TX_SUPERDESC_LEN`, `AR9170_TX_HWDESC_LEN`) are hard-coded invariants.

## `sources/bpf-next/drivers/net/wireless/ath/debug.c`
- Purpose: Small shared utility to stringify `nl80211_iftype`.
- Important symbols: `ath_opmode_to_string()`.
- Dependencies/config: `ath.h`, exported with `EXPORT_SYMBOL`.
- Integration role: Reusable logging helper for ATH-family drivers.
- Risks: No complex logic; unknown interface types collapse to `"UNKNOWN"`.
- Study notes: Covers modern P2P/OCB modes in addition to classic STA/AP/IBSS.

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pattern_detector.c`
- Purpose: DFS radar pattern detector orchestrator. It maps regulatory region to radar specs, maintains per-channel detector sets, and reports radar detections from pulse streams.
- Important symbols: `struct radar_types`, `dfs_domains[]`, `channel_detector_*()`, `dpd_add_pulse()`, `dpd_set_domain()`, `dfs_pattern_detector_init()`.
- Dependencies/config: `dfs_pattern_detector.h`, `dfs_pri_detector.h`, `ath_dbg()`, and `CONFIG_CFG80211_CERTIFICATION_ONUS` gating.
- Integration role: High-level DFS engine above PRI detectors. Consumers feed `struct pulse_event`; the detector fans out to region-specific per-channel `pri_detector` instances.
- Risks: Unsupported/unset DFS region is fail-safe and treated as radar detected. Channel detectors are dynamically allocated per frequency and reset on timestamp wraparound. Region change destroys detector state.
- Study notes: Radar specs are baked in for ETSI/FCC/JP using macros that precompute tolerances and thresholds. Detection returns optional matched `radar_detector_specs` to callers.

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pattern_detector.h`
- Purpose: Public interface and data model for DFS pattern detection.
- Important symbols: `PRI_TOLERANCE`, `struct ath_dfs_pool_stats`, `struct pulse_event`, `struct radar_detector_specs`, `struct dfs_pattern_detector`, `dfs_pattern_detector_init()`.
- Dependencies/config: Linux types/list/nl80211, forward dependency on `struct ath_common`.
- Integration role: ABI between ATH drivers and DFS detector implementation.
- Risks: Structure fields like `radar_spec` and `channel_detectors` are implementation-sensitive despite being visible; callers should treat method pointers as the API surface.
- Study notes: `pulse_event` is the minimal hardware-to-detector input: timestamp, frequency, width, RSSI, chirp.

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pri_detector.c`
- Purpose: Low-level PRI sequence detector used by DFS logic. Tracks pulse queues and candidate PRI sequences, using global singleton pools to amortize allocations.
- Important symbols: `global_dfs_pool_stats`, `pde_get_multiple()`, pool helpers, `pseq_handler_create_sequences()`, `pseq_handler_add_to_existing_seqs()`, `pri_detector_add_pulse()`, `pri_detector_init()`.
- Dependencies/config: `dfs_pattern_detector.h` for radar specs/pulses, `dfs_pri_detector.h` for detector structs, spinlocks for global pools.
- Integration role: Implements the actual pulse-to-sequence matching backend instantiated per radar type/per channel by `dfs_pattern_detector.c`.
- Risks: Shared singleton pools are global and spinlock-protected; misuse across lifetimes would leak or double-return elements. Detection heuristics depend on tolerance math and sequence false-count logic; allocation failure clears state and drops detection progress.
- Study notes: Pulses are stored newest-first; stale entries are dropped by windowing. Detection requires both enough matching pulses and not too many falses relative to `num_pri`.

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pri_detector.h`
- Purpose: Internal/public declarations for PRI detector state objects.
- Important symbols: `struct pri_sequence`, `struct pri_detector`, `pri_detector_init()`, external `global_dfs_pool_stats`.
- Dependencies/config: Linux lists; relies on radar-spec and pulse types from `dfs_pattern_detector.h`.
- Integration role: Bridges detector implementation and higher-level DFS code.
- Risks: Exposes internal fields (`sequences`, `pulses`, counters), so consumers must avoid direct mutation outside the intended methods.
- Study notes: `window_size` and `max_count` are per-detector derived limits, not global constants.

## `sources/bpf-next/drivers/net/wireless/ath/hw.c`
- Purpose: Shared ATH hardware helpers for BSSID mask programming and cycle-counter accounting.
- Important symbols: `ath_hw_setbssidmask()`, `ath_hw_cycle_counters_update()`, `ath_hw_get_listen_time()`.
- Dependencies/config: `ath.h`, register offsets in `reg.h`, device-specific `common->ops->read/write`.
- Integration role: Common utility layer used by hardware-specific ATH drivers to program registers and derive ANI/survey timing.
- Risks: `ath_hw_cycle_counters_update()` must run under `common->cc_lock` per comment. BSSID mask semantics are subtle and intentionally imperfect for multi-BSS filtering.
- Study notes: The long comment on BSSID masks is the main design documentation; it explains why some non-local frames may still be ACKed.

## `sources/bpf-next/drivers/net/wireless/ath/key.c`
- Purpose: Shared ATH key-cache management and cipher programming.
- Important symbols: `ath_hw_keyreset()`, `ath_hw_keysetmac()`, `ath_hw_set_keycache_entry()`, `ath_setkey_tkip()`, `ath_key_config()`, `ath_key_delete()`.
- Dependencies/config: `reg.h` register layout, mac80211 key/cipher constants, `common->crypt_caps` feature flags, optional write-buffer hooks in ops.
- Integration role: Converts mac80211 key requests into hardware key-cache entries, including TKIP’s multi-entry MIC handling.
- Risks: Key-cache programming order is hardware-critical, especially TKIP where inverted key words are written first to avoid transient MIC faults. Slot allocation reserves ranges for TKIP split/combined MIC layouts and can return `-ENOSPC`. Delete intentionally leaves some keys programmed to avoid breaking queued TX.
- Study notes: Pairwise/group/AP/IBSS handling differs mainly in MAC address association and slot reservation policy.

## `sources/bpf-next/drivers/net/wireless/ath/main.c`
- Purpose: Small shared ATH support module: RX skb allocation, beacon ownership check, structured logging, and bus-type string table.
- Important symbols: `ath_rxbuf_alloc()`, `ath_is_mybeacon()`, `ath_printk()`, `ath_bus_type_strings`.
- Dependencies/config: `ath.h`, tracepoint hook `trace_ath_log()`.
- Integration role: Utility layer reused by multiple ATH drivers; `carl9170/rx.c` directly uses `ath_is_mybeacon()`.
- Risks: `ath_rxbuf_alloc()` may over-allocate because kernel skb allocator can round up beyond requested size; code comments call this out.
- Study notes: Logging routes to both printk and tracepoints when a `wiphy` exists.

## `sources/bpf-next/drivers/net/wireless/ath/reg.h`
- Purpose: Shared ATH register offset/bit definitions for stats, BSSID mask, and key-cache programming.
- Important symbols: `AR_STA_ID*`, `AR_BSSMSK*`, cycle-counter regs, `AR_KEYTABLE_*`.
- Dependencies/config: Pure macro header.
- Integration role: Consumed by `hw.c` and `key.c`; these definitions are hardware-programming ABI.
- Risks: Any mismatch in offsets/bit meanings would corrupt hardware state; this file is low-level and tightly coupled to `common->ops->write/read`.
- Study notes: Key-table entry stride is 32 bytes; reserved entries and type values are encoded here.

## `sources/bpf-next/drivers/net/wireless/ath/regd.c`
- Purpose: Shared regulatory-domain logic for ATH devices. Validates EEPROM regdomain/country data, builds/customizes cfg80211 regulatory rules, applies DFS/NO_IR exceptions, and handles dynamic country updates.
- Important symbols: world regdomain tables (`ath_world_regdom_*`), `ath_is_world_regd()`, `ath_reg_notifier_apply()`, `ath_regd_init()`, `ath_regd_get_band_ctl()`, `__ath_regd_init()`.
- Dependencies/config: cfg80211/mac80211 regulatory APIs, data tables from `regd_common.h`, public types/macros from `regd.h`.
- Integration role: Common policy layer between ATH EEPROM regulatory metadata and cfg80211 `wiphy` state.
- Risks: Behavior is highly conditional on initiator (`CORE`, `DRIVER`, `USER`, `COUNTRY_IE`) and build flags like `CONFIG_ATH_REG_DYNAMIC_USER_REG_HINTS`. World-regdomain handling restores a saved copy on core updates. Some policy is intentionally permissive only for specific SKUs/countries.
- Study notes: Radar enforcement is always re-applied on 5 GHz DFS ranges. India has a narrower radar range than other domains in `ath_is_radar_freq()`.

## `sources/bpf-next/drivers/net/wireless/ath/regd.h`
- Purpose: Public regulatory definitions for ATH.
- Important symbols: `enum ctl_group`, CTL constants, country/regdomain flags, `struct country_code_to_enum_rd`, `enum CountryCode`, exported function prototypes.
- Dependencies/config: cfg80211/nl80211 and `ath.h`.
- Integration role: API/header for drivers using shared regulatory code; also defines the country-code namespace used by `regd_common.h`.
- Risks: Country enum is huge and ABI-like within the driver family; typo-level changes would break table lookups.
- Study notes: `COUNTRY_ERD_FLAG` and `WORLDWIDE_ROAMING_FLAG` are the key EEPROM encoding bits.

## `sources/bpf-next/drivers/net/wireless/ath/regd_common.h`
- Purpose: Static data tables backing ATH regulatory logic.
- Important symbols: `enum EnumRd`, `regDomainPairs[]`, `allCountries[]`.
- Dependencies/config: Included by `regd.c`.
- Integration role: Maps EEPROM regdomain values to CTL groups and ISO country codes; `regd.c` searches these arrays extensively.
- Risks: Table-driven policy means bad entries silently produce wrong regulatory behavior. The file includes comments noting ambiguity, e.g. ETSI3_ETSIA CTL mapping.
- Study notes: `WORLD = 0x0199` is treated specially by world-regdomain logic; multiple country codes alias the same regdomain.

## `sources/bpf-next/drivers/net/wireless/ath/spectral_common.h`
- Purpose: Shared ABI definitions for spectral/FFT sample export to userspace.
- Important symbols: bin-count constants, `enum ath_fft_sample_type`, `struct fft_sample_tlv`, `fft_sample_ht20`, `fft_sample_ht20_40`, `fft_sample_ath10k`, `fft_sample_ath11k`.
- Dependencies/config: Pure packed-structure header with big-endian fields.
- Integration role: Binary format contract for debugfs or other sample-export paths across ATH drivers.
- Risks: Structure packing and endian annotations are ABI-critical. `data[]` flexible arrays require callers to size buffers from the leading TLV length.
- Study notes: Comments explicitly say type/length must stay at the front for compatibility.

## `sources/bpf-next/drivers/net/wireless/ath/testmode_i.h`
- Purpose: Internal ATH testmode protocol/version definitions.
- Important symbols: `ATH_TESTMODE_VERSION_MAJOR/MINOR`, `ATH_TM_DATA_MAX_LEN`, `ATH_FTM_EVENT_MAX_BUF_LENGTH`, `enum ath_tm_attr`, `enum ath_tm_cmd`.
- Dependencies/config: None beyond standard headers in consumers.
- Integration role: Stable-ish command/attribute namespace for nl80211 testmode operations, especially WMI and FTM firmware passthrough.
- Risks: This is effectively a userspace ABI; incompatible changes require major-version bumps. WMI/FTM payload size limits are hard-coded.
- Study notes: `ATH_TM_CMD_WMI_FTM` describes segmented firmware transport semantics in comments, but implementation is outside this subset.

## `sources/bpf-next/drivers/net/wireless/ath/trace.c`
- Purpose: Tracepoint instantiation unit for ATH trace events.
- Important symbols: `CREATE_TRACE_POINTS`, inclusion of `trace.h`.
- Dependencies/config: Linux tracepoint framework.
- Integration role: Produces the tracepoint definitions referenced by shared ATH logging.
- Risks: Minimal logic; build/link role only.
- Study notes: All actual event schema lives in `trace.h`.

## `sources/bpf-next/drivers/net/wireless/ath/trace.h`
- Purpose: ATH tracepoint declarations.
- Important symbols: `TRACE_SYSTEM ath`, `TRACE_EVENT(ath_log, ...)`.
- Dependencies/config: `linux/tracepoint.h`, `ath.h`, optional `CONFIG_ATH_TRACEPOINTS`.
- Integration role: `ath_printk()` emits `trace_ath_log()` here when a `wiphy` is available.
- Risks: With `CONFIG_ATH_TRACEPOINTS` disabled, `TRACE_EVENT` is redefined to no-op inline stubs; callers must not rely on side effects.
- Study notes: The event captures device name, driver name, and formatted log message via `__vstring`.

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/Kconfig`
- Purpose: Build-time configuration for the WCN36XX driver and its debugfs support.
- Important symbols/config: `CONFIG_WCN36XX`, `CONFIG_WCN36XX_DEBUGFS`; dependencies on `MAC80211`, `HAS_DMA`, `QCOM_WCNSS_CTRL`, `RPMSG`.
- Dependencies/config: Kconfig only.
- Integration role: Gates compilation of the Qualcomm WCN3660/3680 mobile chipset driver and optional debugfs hooks.
- Risks: Optional dependencies are expressed as `FOO || FOO=n`, allowing build without the provider but not runtime functionality.
- Study notes: Module name is `wcn36xx`.

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/Makefile`
- Purpose: Object composition for the WCN36XX driver.
- Important symbols/config: `wcn36xx-y` object list, conditional `wcn36xx-$(CONFIG_NL80211_TESTMODE) += testmode.o`.
- Dependencies/config: Kbuild.
- Integration role: Defines the link unit contents and testmode optional compilation.
- Risks: Build graph only; missing object/source alignment would fail link/build.
- Study notes: Core pieces in this subset are `debug.o` and `dxe.o`.

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/debug.c`
- Purpose: WCN36XX debugfs support for BMPS toggling, firmware dump commands, and firmware feature-cap reporting.
- Important symbols: `read_file_bool_bmps()`, `write_file_bool_bmps()`, `write_file_dump()`, `read_file_firmware_feature_caps()`, `wcn36xx_debugfs_init()/exit()`.
- Dependencies/config: Built only under `CONFIG_WCN36XX_DEBUGFS`; depends on WCN core structs, PMC helpers, firmware capability helpers, debugfs.
- Integration role: Developer/operator interface layered on top of runtime WCN state and firmware messaging.
- Risks: User input parsing is minimal (`strsep`, `kstrtos32` on up to 5 args). BMPS debugfs writes iterate vif list and directly trigger power-save transitions. `firmware_feat_caps` file is created with write-only mode `0200` even though only `.read` exists, which looks inconsistent.
- Study notes: `ADD_FILE` macro stores dentry handles in `wcn->dfs` for cleanup.

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/debug.h`
- Purpose: Debugfs declarations and no-op stubs for WCN36XX.
- Important symbols: `WCN36xx_MAX_DUMP_ARGS`, `struct wcn36xx_dfs_file`, `struct wcn36xx_dfs_entry`, `wcn36xx_debugfs_init()/exit()`.
- Dependencies/config: Conditional on `CONFIG_WCN36XX_DEBUGFS`.
- Integration role: Lets the main driver embed debugfs state without scattering `#ifdef`s.
- Risks: Header exposes debugfs object layout; consumers must keep it synchronized with `debug.c`.
- Study notes: Stubbed inline implementations make call sites unconditional when debugfs is disabled.

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/dxe.c`
- Purpose: DMA Transfer Engine backend for WCN36XX. Manages TX/RX descriptor rings, coherent BD pools, IRQ handling, BMPS-aware TX kick, RX skb recycling, TX ack timeout, and flush/deinit.
- Important symbols: `wcn36xx_dxe_alloc_ctl_blks()`, `wcn36xx_dxe_init_descs()`, `wcn36xx_dxe_tx_frame()`, `wcn36xx_dxe_rx_frame()`, `reap_tx_dxes()`, `wcn36xx_irq_tx_complete()`, `wcn36xx_irq_rx_ready()`, `wcn36xx_dxe_tx_flush()`, `wcn36xx_dxe_init()/deinit()`.
- Dependencies/config: WCN36XX register/memory constants from unseen headers, DMA API, IRQ API, Qualcomm SMEM state, mac80211 TX status APIs.
- Integration role: Hardware data-path engine under the WCN36XX driver. TX/RX queues, completion IRQs, and power-state signaling all converge here.
- Risks: Ring management is concurrency-heavy with per-channel spinlocks and DMA ordering barriers (`dma_rmb`, `dma_wmb`, `wmb`). TX descriptors come in BD/SKB pairs; ring-full detection stops all mac80211 queues. TX ack tracking is single-slot (`wcn->tx_ack_skb`), so completion ordering assumptions matter. RX allocation failure reuses old skb and drops the just-received packet.
- Study notes: Low-priority TX in BMPS does not poke the DXE register; it toggles Qualcomm SMEM state bits instead. RX rings are pre-filled with skbs and ownership flips on descriptor valid bits.
