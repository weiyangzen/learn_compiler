## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/wmi.c`
- Purpose: host-side implementation of the ath6kl WMI control/data protocol. It builds firmware command packets, parses firmware events, manages per-AC stream state, and bridges firmware activity into cfg80211/mac80211-facing driver callbacks.
- Important symbols: `ath6kl_wmi_cmd_send()` is the central transmit path; `ath6kl_wmi_proc_events()`/`ath6kl_wmi_proc_events_vif()` are the event dispatchers; `ath6kl_wmi_sync_point()` coordinates control/data ordering across WMM endpoints; `ath6kl_wmi_connect_cmd()`, scan/power/key/WoW/P2P helpers are the public command builders; `ath6kl_wmi_get_rate()` maps firmware rate indices through `wmi_rate_tbl*`.
- Data-path helpers: `ath6kl_wmi_dix_2_dot3()`, `ath6kl_wmi_dot3_2_dix()`, `ath6kl_wmi_dot11_hdr_remove()`, and `ath6kl_wmi_data_hdr_add()` handle encapsulation and WMI metadata/header insertion. `ath6kl_wmi_implicit_create_pstream()` derives WMM priority and opportunistically creates implicit QoS streams.
- Dependencies/integration: tightly coupled to `struct wmi`/protocol structs from `wmi.h`, endpoint mapping from HTC, Linux networking (`sk_buff`, `ethhdr`, `iphdr`), cfg80211 event APIs, regulatory tables from `regd*.h`, and many driver-local callbacks such as `ath6kl_connect_event()`, `ath6kl_control_tx()`, `ath6kl_indicate_tx_activity()`, `ath6kl_tm_rx_event()`.
- Risks: several explicit locking concerns (`ath6kl_get_vif_by_index()` and `ath6kl_wmi_relinquish_implicit_pstream_credits()` have `FIXME` notes); many parsers do only minimal length checks and then walk variable-length payloads; `ath6kl_wmi_delete_pstream_cmd()` updates `wmi->fat_pipe_exist` outside the protected section; `ath6kl_wmi_tx_status_event_rx()` tracks only one outstanding copied management frame; `wmi->traffic_class == 100` workaround is documented as nonsensical.
- Study notes: this file is the behavioral center of ath6kl firmware interaction. Read it alongside `wmi.h` to understand wire layout, then trace from `ath6kl_wmi_cmd_send()` outward to specific command builders and from `ath6kl_wmi_control_rx()` inward to cfg80211 callbacks.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/wmi.h`
- Purpose: complete WMI/WMIX protocol definition for ath6kl. It declares wire-format structs, command/event IDs, bitfields, enums, thresholds, and the public WMI API used by the rest of the driver.
- Important symbols/configuration: `struct wmi`, `struct wmi_data_hdr`, `struct wmi_cmd_hdr`, `enum wmi_cmd_id`, `enum wmi_event_id`, `enum wmi_sync_flag`, packed command/event payload structs, rate definitions, WoW/P2P/AP-mode structures, and helper accessors like `wmi_data_hdr_get_*()`.
- ABI role: this is the host/firmware contract. The heavy use of `__packed`, little-endian fields, flexible arrays, and fixed command IDs means layout stability matters for interoperability with firmware blobs.
- Dependencies: Linux 802.11 and skbuff types, HTC endpoint definitions, and driver-private types such as `enum ath6kl_crypto_type` / `struct ath6kl_htcap` coming from other headers.
- Risks: protocol density makes this header easy to misuse; many flexible-array messages require exact caller length validation. One visible correctness hazard is `#define P2P_FLAG_HMODEL_REQ (0x00000002)`, which duplicates `P2P_FLAG_MACADDR_REQ` and likely collides semantically in `ath6kl_wmi_p2p_info_event_rx()`.
- Study notes: treat this as the authoritative protocol map. Cross-reference each command/event struct with the corresponding send/receive handler in `wmi.c`; pay attention to packed layout, enum value reuse, and how 32-bit vs 64-bit rate masks are encoded.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/Kconfig`
- Purpose: build-time feature matrix for ath9k, ath9k_htc, ath9k common/hardware components, debug support, DFS, WoW, rfkill, spectral scan, RNG, and EEPROM-loader variants.
- Important configuration: `ATH9K`, `ATH9K_PCI`, `ATH9K_AHB`, `ATH9K_HTC` choose bus/driver families; `ATH9K_DEBUGFS`, `ATH9K_TX99`, `ATH9K_DFS_CERTIFIED`, `ATH9K_WOW`, `ATH9K_CHANNEL_CONTEXT`, `ATH9K_COMMON_SPECTRAL` gate optional features and code size.
- Dependencies/integration: pulls in `MAC80211`, `HAS_DMA`, `PCI`, `USB`, `OF`, `PM`, `DEBUG_FS`, `CFG80211_CERTIFICATION_ONUS`, `RFKILL`, `HW_RANDOM`, `RELAY`; several options `select` shared ath/mac80211 components.
- Risks: multiple options are certification- or platform-sensitive (`TX99`, `DFS_CERTIFIED`, WoW, rfkill polling). Enabling them changes operational behavior, not just diagnostics. `ATH9K_DFS_CERTIFIED` is explicitly a build-time policy gate, not runtime detection.
- Study notes: this file explains why some source files are conditionally compiled and which runtime features are intentionally locked behind kernel config rather than device capability probing.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/Makefile`
- Purpose: object composition for ath9k, ath9k_hw, ath9k_common, ath9k_htc, and the PCI EEPROM loader.
- Important configuration mapping: `ath9k-y` defines the core PCI/AHB mac80211 driver pieces; `ath9k_hw-y` contains chipset/HAL-style register logic; `ath9k_common-y` holds shared support; `ath9k_htc-y` is the USB/HTC variant. Feature flags append `mci.o`, `wow.o`, `dfs.o`, `rng.o`, `debug.o`, `common-spectral.o`, etc.
- Integration role: this is the concrete bridge from Kconfig symbols to link-time driver shape. It shows ath9k and ath9k_htc sharing `ATH9K_HW` and `ATH9K_COMMON` while keeping separate transport/front-end objects.
- Dependencies: directly tied to the symbols declared in `Kconfig`, especially `CONFIG_ATH9K_*`, `CONFIG_ATH9K_HTC_*`, and `CONFIG_ATH9K_COMMON_*`.
- Risks: conditional object selection means behavior and available symbols vary materially by config; investigations must account for which objects are actually linked for a given kernel build.
- Study notes: use this as the map for source ownership. It quickly tells you whether a behavior lives in the common layer, hardware layer, bus glue, or the HTC USB stack.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ahb.c`
- Purpose: AHB/platform-bus glue for ath9k on SoC-integrated radios described via device tree.
- Important symbols: `ath9k_of_match_table` maps DT compatibles to device IDs; `ath_ahb_bus_ops` supplies bus callbacks; `ath_ahb_probe()` allocates `ieee80211_hw`, maps MMIO, requests IRQ, and calls `ath9k_init_device()`; `ath_ahb_remove()` tears everything down.
- Dependencies/integration: depends on OF/platform APIs, mac80211 `ieee80211_alloc_hw()`, ath9k core entry points (`ath9k_fill_chanctx_ops()`, `ath9k_init_device()`, `ath9k_deinit_device()`), and bus-agnostic ops consumed by the core.
- Behavioral note: EEPROM reads are intentionally unsupported here (`ath_ahb_eeprom_read()` always errors), implying calibration/config must come from an external mechanism appropriate to the SoC platform.
- Risks: probe ordering is straightforward, but failure handling assumes `request_irq()` precedes device init and must be undone manually. Since EEPROM access is stubbed out, platform integration quality depends on outside provisioning.
- Study notes: this is pure transport/platform attach code. It is useful for understanding how ath9k core gets instantiated outside PCI, but nearly all radio behavior lives elsewhere.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ani.c`
- Purpose: Adaptive Noise Immunity implementation for ath9k. It monitors PHY/MIB error rates and tunes OFDM/CCK receive sensitivity knobs to trade off noise rejection versus weak-signal reception.
- Important symbols: static tuning tables `ofdm_level_table` and `cck_level_table`; `ath9k_ani_reset()`, `ath9k_hw_ani_monitor()`, `ath9k_hw_set_ofdm_nil()`, `ath9k_hw_set_cck_nil()`, `ath9k_ani_restart()`, and MIB helpers `ath9k_enable_mib_counters()` / `ath9k_hw_disable_mib_counters()`.
- Dependencies/integration: uses hardware register macros (`REG_READ/WRITE`, `AR_PHY_ERR_*`, `AR_MIBC`), chip revision predicates (`AR_SREV_*`), driver stats/config in `struct ath_hw`, and lower-level `ath9k_hw_ani_control()` from the hardware ops layer.
- Behavior: counters are sampled over listen time, converted to OFDM/CCK error rates, and compared against thresholds from `ani.h`. The code both raises immunity on high error rates and lowers it conservatively when the channel looks clean.
- Risks: tuning is heavily revision- and mode-dependent; wrong thresholds or reset cadence can hurt sensitivity or stability. The logic assumes valid listen time and correct hardware counter semantics. There is also a visible style issue: a stray trailing-whitespace line in `ath9k_hw_ani_monitor()` but no functional effect.
- Study notes: read with `ani.h` and the hardware ANI control implementation. The comments explaining MRC/CCK and weak-signal tradeoffs are useful context for why ANI treats OFDM and CCK differently.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ani.h`
- Purpose: public constants and state structures for ANI.
- Important symbols/configuration: trigger thresholds (`ATH9K_ANI_*TRIG_*`), RSSI thresholds, ANI period/poll interval, command bits in `enum ath9k_ani_cmd`, `struct ath9k_mib_stats`, `struct ath9k_ani_default`, `struct ar5416AniState`, and `struct ar5416Stats`.
- Integration role: supplies the policy constants and per-device state layout consumed by `ani.c` and lower hardware code. `BEACON_RSSI(ahp)` abstracts the current RSSI source.
- Dependencies: relies on `struct ath_hw` users elsewhere for embedding `ar5416AniState`/stats and on register-programming code that interprets ANI command bits.
- Risks: these are effectively tuning constants baked into the driver; changing them affects radio performance and may have chipset-specific consequences. `ah_mibStats` is a macro alias into `stats.ast_mibstats`, so structure layout assumptions matter.
- Study notes: this header is the compact summary of ANI policy. It is the quickest place to see the thresholds that drive the adaptation logic in `ani.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/antenna.c`
- Purpose: antenna diversity / antenna-combining decision logic for selected ath9k chip families, especially AR9285 and later derivatives with EEPROM-programmed diversity controls.
- Important symbols: decision helpers `ath_is_alt_ant_ratio_better()`, `ath_ant_div_comb_alt_check()`, `ath_lnaconf_alt_good_scan()`, `ath_ant_set_alt_ratio()`, `ath_ant_try_scan()`, `ath_ant_try_switch()`, `ath_ant_short_scan_check()`, and the main runtime entry `ath_ant_comb_scan()`.
- Behavior: accumulates packet counts and RSSI from main/alt chains, estimates whether the alternate LNA path or combined modes are better, performs “quick scans” through LNA configurations, and programs updated diversity/fast-div-bias settings via `ath9k_hw_antdiv_comb_conf_set()`.
- Dependencies/integration: depends on `struct ath_ant_comb`, `struct ath_hw_antcomb_conf`, receive status fields (`rs_rssi_ctl[]`, `rs_moreaggr`), debug/stat macros, jiffies/timers, and hardware accessor functions defined elsewhere in ath9k.
- Risks: heuristic-heavy code with many chipset-specific magic thresholds and state-machine branches. Correctness depends on RSSI semantics, packet count windows, and LNA config encodings matching hardware expectations. Mis-tuning here can degrade receive quality in subtle ways.
- Study notes: the long header comment is important; it explains how EEPROM bits map to hardware diversity settings. For code reading, first understand the LNA mode encodings, then follow `ath_ant_comb_scan()` as the orchestrator.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar5008_initvals.h`
- Purpose: static register initialization tables for AR5008/AR5416-class hardware. These arrays are firmware-like hardware programming data embedded in the driver.
- Important symbols: `ar5416Modes`, `ar5416Common`, `ar5416BB_RfGain`, `ar5416Bank6TPC`, and `ar5416Addac`. They encode address/value sequences, often with per-band or per-channel-width variants.
- ABI/binary-tooling role: this is effectively hardware bring-up data, not logic. Consumers elsewhere will iterate these tables to program PHY/MAC/BB registers during reset/init, so exact values and ordering matter.
- Dependencies/integration: depends on chipset-specific init code elsewhere to select the correct column (5G/2G, HT20/HT40, etc.) and write values to MMIO registers.
- Risks: opaque magic numbers dominate; any change is high-risk without vendor documentation or hardware validation. Duplicated addresses with different sequential values indicate scripted analog/addac programming where write order is significant.
- Study notes: treat this file as data, not algorithmic code. Useful questions are which init path selects each table and how band/mode columns map to runtime channel configuration.
