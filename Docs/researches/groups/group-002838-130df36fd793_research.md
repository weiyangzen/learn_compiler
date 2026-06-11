## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/phy.c`
Purpose: MT76x2 PHY-side gain, TX power, TX delay, TSSI compensation, and per-channel AGC adjustment logic for the shared `mt76x02_dev`.

Important symbols/configuration: `mt76x2_apply_gain_adj()` applies EEPROM/MCU-derived high-gain offsets; `mt76x2_phy_set_txpower_regs()` programs PA/TX ALC/RF gain registers by band and external PA presence; `mt76x2_phy_set_txpower()` computes per-chain/base power from `mt76x2_get_power_info()`, rate-power tables, bandwidth deltas, and clamps chain gain to `0x2f`; `mt76x2_phy_tssi_compensate()` runs a two-phase MCU TSSI flow and optional DPD calibration; `mt76x2_phy_update_channel_gain()` dynamically changes AGC/RXO thresholds based on averaged RSSI and channel width.

Dependencies: heavily uses `mt76_rr/wr/rmw[_field]`, EEPROM/calibration state in `dev->cal`, rate-power helpers from `mt76x02_phy`, MCU commands (`mt76x2_mcu_tssi_comp`, `mt76x02_mcu_calibrate`), and mac80211 channel/band/width enums.

Integration role: this is the runtime PHY tuning layer called after channel changes and during periodic calibration, bridging static EEPROM power data with live temperature/RSSI/bandwidth behavior.

Risks: many magic register values are band/PA-specific; `target_power_delta[1]` is computed against `chain[0].target_power`, which is unusual and worth double-checking; AGC/radar handling is register-order sensitive; TSSI/DPD path depends on calibration flags and may silently skip work.

Study notes: follow the sequence `get_power_info -> get_rate_power -> limit -> compute base_power/txp_0/txp_1 -> program txpower`; the low-gain path pivots mainly on RSSI thresholds plus width/band/ext-LNA conditions.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb.c`
Purpose: USB bus glue for MT76x2U, including device ID matching, probe/remove, suspend/resume, and module registration.

Important symbols/configuration: `mt76x2u_device_table[]` enumerates supported USB IDs; `mt76x2u_probe()` allocates the core device with `mt76_alloc_device`, resets the USB device, initializes MCU/USB plumbing, validates ASIC revision with `is_mt76x2()`, then registers hardware; `drv_ops` wires mt76/mac80211 callbacks used by the core; suspend stops RX and resume restarts RX then reinitializes hardware.

Dependencies: Linux USB core, module firmware metadata, mt76 USB helpers (`mt76u_init`, `mt76u_queues_deinit`), mt76x02 shared station/channel callbacks, and device-specific registration/hardware init in `mt76x2u_*`.

Integration role: entrypoint that binds the USB transport to the generic mt76/mt76x02 logic and hands off to the per-device initialization path.

Risks: `usb_reset_device()` during probe is intrusive; resume does a fairly heavy `mt76x2u_init_hardware()` path; error cleanup must balance `usb_get_dev()` and queued resources correctly.

Study notes: the bus-specific differentiation is narrow here; most functionality is delegated into `usb_init.c`, `usb_main.c`, `usb_mcu.c`, and shared mt76x02 code.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_init.c`
Purpose: USB hardware bring-up and teardown for MT76x2U: power, RF, EEPROM fetch, DMA setup, MAC reset, queue/key table reset, and final device registration.

Important symbols/configuration: `mt76x2u_init_dma()` enables USB bulk RX/TX and explicitly disables RX aggregation to keep one frame per URB; `mt76x2u_power_on[_rf/_rf_patch]()` toggles vendor CFG registers for MTCMOS/BBP/RF domains; `mt76x2u_init_eeprom()` reads the full EEPROM window via MMIO; `mt76x2u_init_hardware()` sequences WLAN reset, firmware init, DMA idle wait, MCU init, MAC reset, WCID/key table clearing, beacon config, CR load, PHY path/TXDAC setup, then stops MAC; `mt76x2u_register_device()` allocates MCU buffer/queues, initializes hardware, decides VHT support by ASIC revision, registers the mac80211 device, and seeds txpower/debugfs.

Dependencies: low-level register access, mt76 USB queue allocation, firmware init in `usb_mcu.c`, MAC reset/stop in `usb_mac.c`, EEPROM parsing, mt76x02 device init, and mac80211 registration.

Integration role: central transport-specific initialization layer between probe and the runtime IEEE80211 ops.

Risks: bring-up is strongly ordered and register-magic heavy; failure after partial hardware power-on must rely on cleanup paths; VHT is disabled for revision `0x76320044` via hardcoded revision check.

Study notes: read this as the definitive startup sequence for USB variants; it also shows which persistent device state is sourced from EEPROM before runtime operation.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mac.c`
Purpose: MT76x2U MAC-side reset/stop helpers plus crystal/XO fixups.

Important symbols/configuration: `mt76x2u_mac_fixup_xtal()` derives XO trim from EEPROM fields `MT_EE_XTAL_TRIM_{1,2}`, applies signed offset, adjusts SIFS/CC delay, initializes FCE behavior, and selects `MT_XO_CTRL7` value from NIC config; `mt76x2u_mac_reset()` initializes DMA/PBF/WMM/MAC registers and calls the XTAL fixup; `mt76x2u_mac_stop()` disables RTS retry limit, ED/40MHz blockers, waits for USB DMA/page counters/MAC idle, may pulse BBP CORE reset bits if stop stalls, then restores RTS config.

Dependencies: EEPROM getters, mt76 register helpers, device-ID helpers like `is_mt7612()`, and USB DMA status registers.

Integration role: provides the lower-level MAC lifecycle primitives used during bring-up, channel switch, suspend/resume recovery, and cleanup.

Risks: stop path polls many raw registers with magic addresses (`0x0438`, `0x0a30`, `0x0a34`) and fallback toggles BBP reset bits; if hardware semantics change, this is fragile.

Study notes: XTAL/SIFS tuning is not cosmetic; it adjusts timing/FCE behavior early and is part of a stable init baseline for the USB variant.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_main.c`
Purpose: mac80211 operation table and main runtime control flow for MT76x2U.

Important symbols/configuration: `mt76x2u_start()` starts MAC and schedules `mac_work`; `mt76x2u_stop()` stops TX and hardware; `mt76x2u_set_channel()` disables TBTT, stops MAC, calls PHY channel programming, resets channel counters, resumes MAC, and reenables TBTT; `mt76x2u_config()` updates promiscuous filter state and transmit power, including SAR adjustment and 2x2 per-chain conversion (`-6` dB).

Dependencies: mac80211 `ieee80211_ops`, mt76x02 core helpers for TX/filter/BSS/scan/station/key handling, and MT76x2-specific channel/txpower routines.

Integration role: this is the operational face exposed to mac80211 once USB registration succeeds.

Risks: power-level handling assumes 2x2 chain split; monitor-mode branch toggles promisc based on current `IEEE80211_CONF_MONITOR` flag and should be read carefully; channel update occurs after mutex unlock via `mt76_update_channel()`.

Study notes: most ops are inherited from shared mt76x02 code; device-specific logic is concentrated in start/stop/config/channel.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mcu.c`
Purpose: USB firmware transport for ROM patch and main firmware download, plus final MCU radio/function enable.

Important symbols/configuration: fixed offsets `MT76U_MCU_{ILM,DLM,ROM_PATCH}_OFFSET`; small class/vendor control payload helpers `mt76x2u_mcu_load_ivb()`, `...enable_patch()`, `...reset_wmt()`; `mt76x2u_mcu_load_rom_patch()` optionally takes a hardware semaphore, checks already-patched status, requests `MT7662_ROM_PATCH`, enables USB DMA/FCE, sends patch payload, enables/reset WMT, and polls patch-ready bit; `mt76x2u_mcu_load_firmware()` validates firmware header lengths, logs versions, resets MCU, enables FCE, loads ILM/DLM, starts IVB, and records ethtool fw version.

Dependencies: Linux firmware API, USB vendor/class requests via mt76 USB core, firmware/patch header structs from shared mt76x02 code, and register-based handshake bits.

Integration role: transport-specific firmware loader required before higher-level MCU commands and full hardware init can proceed.

Risks: payload sizes and offsets are ABI-critical; ROM patch path differs by silicon revision (`MT76XX_REV_E3`) and protection mode; failure handling releases firmware and semaphore but leaves partially configured DMA/FCE state.

Study notes: the repeated FCE/USB-DMA setup explains how firmware data is tunneled over USB before the main data path is live.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_phy.c`
Purpose: channel programming and periodic PHY calibration worker for the USB variant.

Important symbols/configuration: `mt76x2u_phy_channel_calibrate()` runs LC/TX LOFT/TXIQ/RXIQC/temp/TX shaping MCU calibrations, conditionally stopping/resuming MAC, then reapplies gain adjustment and EDCCA init; `mt76x2u_phy_calibrate()` is the delayed work callback that chains channel calibration, TSSI compensation, and channel-gain update; `mt76x2u_phy_set_channel()` derives `bw`, `bw_index`, and `ch_group_index` from `cfg80211_chan_def`, updates RX gain, PA/tx delay/txpower, programs band/bandwidth/ext CCA mapping, calls MCU channel/gain init, runs initial RXDCOC/RC/TSSI sequences, seeds AGC registers, and schedules future calibration.

Dependencies: shared MT76x2 PHY helpers, shared mt76x02 PHY/MCU routines, mac80211 channel definitions, and USB MAC stop/resume helpers.

Integration role: main channel-switch path for USB devices; ties EEPROM-derived RX gain and txpower state to per-channel MCU/hardware programming.

Risks: bandwidth/group derivation uses hardcoded channel arithmetic and `WARN_ON` fallback for 80 MHz groups; scan mode skips the deeper calibration tail; many AGC/TSSI defaults are magic constants.

Study notes: this file is the best place to study how bandwidth/channel center frequency feeds both BBP register setup and MCU channel arguments.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/Kconfig`
Purpose: build-time feature selection for MT7915 PCIe and MT798x WMAC support.

Important symbols/configuration: `MT7915E` is a tristate depending on `MAC80211` and `PCI`, selecting `MT76_CONNAC_LIB`, `WANT_DEV_COREDUMP`, and `RELAY`; `MT798X_WMAC` is a bool layered on `MT7915E`, gated by MediaTek arch or `COMPILE_TEST`, and selects `REGMAP`.

Dependencies: kbuild/Kconfig symbols only; no runtime logic here.

Integration role: controls whether the mt7915 driver objects and optional SoC WMAC support are compiled, and whether devcoredump infrastructure is reachable through selected configs.

Risks: `MT798X_WMAC` cannot stand alone; reviewers should note that `WANT_DEV_COREDUMP` and `RELAY` are auto-selected when `MT7915E` is enabled.

Study notes: the help text explicitly distinguishes PCIe MT7915 from integrated MT7981/7986 WMAC reuse.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/Makefile`
Purpose: object composition for the mt7915 driver.

Important symbols/configuration: base object `mt7915e.o` is built from `pci.o init.o dma.o eeprom.o main.o mcu.o mac.o debugfs.o mmio.o`; optional objects add `testmode.o`, `soc.o`, and `coredump.o` behind `CONFIG_NL80211_TESTMODE`, `CONFIG_MT798X_WMAC`, and `CONFIG_DEV_COREDUMP`.

Dependencies: direct mapping from Kconfig to translation units.

Integration role: shows which source files are always part of the PCIe driver versus feature-gated.

Risks: `coredump.o` is independently gated by `CONFIG_DEV_COREDUMP`, so code in headers must compile cleanly with stubs when absent.

Study notes: the main research subset spans both unconditional core files and this optional coredump path.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/coredump.c`
Purpose: firmware crash snapshot collection and submission through Linux `devcoredump`.

Important symbols/configuration: module param `coredump_memdump`; per-chip memory layouts in `mt7915_mem_regions`, `mt7916_mem_regions`, `mt798x_mem_regions`; `mt7915_coredump_get_mem_layout()` and `_get_mem_size()` size the optional memory dump; `mt7915_coredump_new()` stamps GUID and timestamp under `dump_mutex`; `mt7915_coredump_fw_state/trace/stack/task/context()` read firmware debug registers into a packed text/binary report; `mt7915_coredump_build()` assembles the final `mt7915_coredump` buffer, optionally appending captured memory.

Dependencies: Linux devcoredump/vmalloc/GUID/time APIs, register helpers, and structures declared in `coredump.h`.

Integration role: paired with `mac.c` crash handling; `dump_work` populates `crash_data->memdump_buf`, then this file packages and publishes it.

Risks: large memory dumps are only optional but can be substantial; register interpretation differs between 7915 and 7916/798x; `mt7915_coredump_register()` leaks `crash_data` if `memdump_buf_len==0`? no, that is intentional ownership, but reviewers should watch early-return branches around optional memory allocation.

Study notes: the collected report is mostly a compact introspection format rather than a raw full-core image unless `coredump_memdump=1`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/coredump.h`
Purpose: shared crash-dump ABI for mt7915 devcoredump support, with config-dependent stubs.

Important symbols/configuration: packed export structures `mt7915_coredump`, `mt7915_coredump_mem`, `mt7915_mem_hdr`, and `mt7915_mem_region`; API surface `mt7915_coredump_get_mem_layout/new/submit/register/unregister`; `#ifdef CONFIG_DEV_COREDUMP` provides real declarations, else inline stubs.

Dependencies: `mt7915.h` for device types and `ETHTOOL_FWVERS_LEN`, kernel GUID packing, and compile-time config.

Integration role: defines the report layout consumed by `coredump.c` and the stubbed interface used by the rest of the driver.

Risks: structure packing and flexible arrays are part of the dump format; any field reorder/change would affect userspace parsers of generated coredumps.

Study notes: the string fields (`magic`, `fw_state`, trace labels) make the binary intentionally partly self-describing.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/debugfs.c`
Purpose: extensive debugfs surface for runtime tuning, diagnostics, firmware logging, queue introspection, txpower inspection/override, SER testing, and per-station debugging.

Important symbols/configuration: debugfs attributes for implicit TXBF, radar trigger, MURU debug/stats, system recovery injection/reporting, firmware WM/WA log control, relay-backed binary fwlog, firmware utilization, hardware queue dumps, xmit queues, rate/path txpower views and setters, TWT stats, RF register access, and per-station fixed-rate control/hw queue views. `mt7915_init_debugfs()` registers the tree; `mt7915_debugfs_rx_fw_monitor()` and `mt7915_debugfs_rx_log()` feed relay logs.

Dependencies: Linux debugfs, relayfs, seq_file, mac80211 station iteration, MCU helpers (`mt7915_mcu_*`), and EEPROM capability queries for radar background.

Integration role: primary operator/diagnostic interface layered on top of normal driver behavior; also used to exercise SER and firmware logging paths.

Risks: many write knobs directly change firmware/hardware state; `sys_recovery` can trigger resets or firmware assert; txpower setter parses user input into a firmware request and updates `txpower_cur`, so invalid or partial values can skew runtime behavior.

Study notes: this file is a good map of observability/control features exposed by the driver; the txpower and SER paths reveal firmware control interfaces not obvious elsewhere.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/dma.c`
Purpose: DMA ring topology, queue allocation, WED integration, start/stop/reset, and NAPI TX cleanup for mt7915-class devices.

Important symbols/configuration: `mt7915_dma_config()` maps abstract RX/TX/MCU queues to concrete ring IDs and interrupt bits, with distinct layouts for MT7915 vs MT7916/MT798x and WED vs non-WED; `mt7915_dma_prefetch()` programs prefetch SRAM boundaries; `mt7915_dma_disable/start/enable()` control WFDMA engines, interrupts, and reset bits across one or two HIFs; `mt7915_dma_init()` allocates all TX/MCU/RX rings, including WED-special TX free queues; `mt7915_dma_reset()` flushes queues/tokens and rebuilds DMA without full reallocation.

Dependencies: mt76 DMA core, connac queue helpers, WED APIs, device-type predicates, and IRQ enable/disable hooks.

Integration role: transport core for PCIe/SoC variants; almost every recovery/startup path depends on these queue definitions and DMA lifecycle routines.

Risks: queue mapping is highly silicon- and topology-specific; WED branches alter ring bases, interrupt masks, queue flags, and token sizing; reset ordering must preserve queues associated with WED TX-free paths.

Study notes: follow `dma_config -> dma_init -> dma_enable/start`; the macros `RXQ_CONFIG/TXQ_CONFIG/MCUQ_CONFIG` encode the queue-routing matrix compactly.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.c`
Purpose: EEPROM/efuse/default-bin loading, precal data retrieval, capability parsing, and target-power extraction for mt7915-class devices.

Important symbols/configuration: module param `enable_6ghz`; `mt7915_eeprom_load_precal()` pulls group/DPD precal blobs from MTD or nvmem when in flash mode and EEPROM flags say precal exists; `mt7915_check_eeprom()` validates chip ID against runtime silicon; `mt7915_eeprom_name()` selects the default EEPROM blob by chip and ADIE SKU; `mt7915_eeprom_load()` reads EEPROM from persistent storage or efuse blocks; `mt7915_eeprom_parse_band_config()` resolves per-band capability, including 5G/6G override and forced flash-mode when switching dual-capable EEPROMs; `mt7915_eeprom_parse_hw_cap()` computes chainmask/antenna mask and DBDC stream partitioning; txpower helpers compute per-band/chain target power and rate delta.

Dependencies: firmware API, mt76 EEPROM/of/nvmem helpers, MCU efuse read helpers, silicon/ADIE detection, and constants from `eeprom.h`.

Integration role: source of persistent hardware identity, band capability, antenna topology, calibration blobs, MAC addresses, and txpower baselines before wiphy registration.

Risks: flash/efuse/default fallback paths are subtle; enabling 6 GHz can rewrite in-memory EEPROM band-selection bits and force buffer mode; chain/path logic differs across 7915/7916/798x/7975/7976 combinations.

Study notes: the power-reading functions are worth tracing with `mt7915_tssi_enabled()` because non-TSSI hardware adds compensation bytes differently by EEPROM format version.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.h`
Purpose: EEPROM field map, calibration-size constants, band/path bitfields, rate-group metadata, and small inline helpers.

Important symbols/configuration: offsets like `MT_EE_WIFI_CONF`, `MT_EE_TX0_POWER_*`, `MT_EE_PRECAL[_V2]`; calibration sizes for different chips/ADIEs; band-select and TSSI bit masks; enums for ADIE SKU, band selection, and SKU rate groups; inline helpers `mt7915_get_channel_group_5g/6g`, `mt7915_tssi_enabled()`, `mt7915_get_cal_group_size()`, `mt7915_get_cal_dpd_size()`; exported `mt7915_sku_group_len[]`.

Dependencies: `mt7915.h`, kernel bitfield helpers, and runtime silicon/ADIE predicates.

Integration role: shared constants/inline policy used by EEPROM parsing, txpower initialization, and debugfs txpower presentation.

Risks: offsets and group calculations are hardware ABI; the 6 GHz path often returns zero or alternate sizes when unsupported, so callers must treat zero/invalid carefully.

Study notes: this header is the fastest way to understand EEPROM layout versioning between v1 and v2 hardware.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/init.c`
Purpose: top-level device initialization and registration, including interface limits, thermal/LED setup, txpower initialization, wiphy capability construction, extra PHY creation, hardware bring-up, and teardown.

Important symbols/configuration: interface combination tables `if_limits/if_comb`; thermal sysfs/cooling-device hooks and hwmon group; LED PWM/blink programming; `__mt7915_init_txpower()` derives channel max power from EEPROM target power, rate/path limits, and chain count; `mt7915_init_wiphy()` sets mac80211/wiphy capabilities, ext features, HT/VHT/HE stream caps, antennas, and optional radar-background feature; `mt7915_mac_init()` seeds per-band MAC defaults; `mt7915_alloc_ext_phy()` and `mt7915_register_ext_phy()` implement DBDC second-phy registration; `mt7915_wfsys_reset()` handles chip-family-specific subsystem reset; `mt7915_register_device()` is the master registration flow; `mt7915_unregister_device()` unwinds it.

Dependencies: mac80211/wiphy/thermal/hwmon/of/LED infrastructure, EEPROM parsing, DMA/MCU/MAC helpers, coredump registration, and mt76 core registration APIs.

Integration role: central orchestrator for the mt7915 family from raw device object to fully registered radio(s).

Risks: init ordering is dense and chip-family dependent; `band_config()` rebinds main PHY to band1 for some single-ADIE MT798x cases; capability exposure is partly derived from EEPROM and partly from silicon heuristics, so wrong EEPROM data affects public wiphy behavior.

Study notes: `register_device()` plus `init_hardware()` is the main control-flow spine; read alongside `eeprom.c`, `dma.c`, and `mac.c`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mac.c`
Purpose: MAC datapath, RX/TX descriptor handling, statistics, watchdog/reset/recovery, radar/DFS control, TWT scheduling, and miscellaneous runtime maintenance for mt7915-class devices.

Important symbols/configuration: DFS radar spec tables for ETSI/FCC/JP; `mt7915_rx_get_wcid()` handles multicast-to-vif fallback; `mt7915_mac_sta_poll()` updates airtime/GI/ACK signal from WTBL counters; `mt7915_mac_fill_rx()` is the core RX descriptor parser, handling band selection, checksum/FCS/MIC/decrypt flags, optional header translation reversal, radiotap HE decode, A-MSDU state, and WED PPE tagging; `mt7915_tx_prepare_skb()` builds TXWI + connac firmware TXP and consumes tx tokens; `mt7915_mac_tx_free[_v0]()` reclaims tokens from firmware free notifications; `mt7915_rx_check()`/`queue_rx_skb()` dispatch packet types; statistics functions update MIB counters and noise floor; reset code spans `mt7915_reset()`, `mt7915_mac_reset_work()`, `mt7915_mac_full_reset()`, and `mt7915_mac_dump_work()`; TWT logic validates requests, allocates flow IDs/table IDs, schedules agreements, and tears them down.

Dependencies: mt76 connac2 TX/RX helpers, DMA queue/token APIs, mac80211 station/TWT APIs, coredump hooks, MCU control for SER/DFS/TWT/rate control, and many chip-family-specific registers.

Integration role: this is the runtime core of the mt7915 family driver, linking firmware events, DMA completions, mac80211-facing RX/TX semantics, watchdog work, and recovery.

Risks: descriptor parsing is complex and security-sensitive; many branches depend on packet type, header translation, cipher mode, and silicon generation; reset/recovery paths interleave NAPI, worker, WED, DMA, firmware, and queue state; TWT scheduling relies on in-driver linked-list ordering and agreement limits.

Study notes: high-value study areas are `mt7915_mac_fill_rx()` for receive ABI, `mt7915_mac_tx_free()` for completion semantics, and `mt7915_mac_reset_work()` for firmware-driven recovery flow.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mac.h`
Purpose: MAC-local constants and small packed structs shared by `mac.c` and related code.

Important symbols/configuration: TX-free and TXS bitfield definitions (`MT_TX_FREE_*`, `MT_TXS*`); DFS configuration structs `mt7915_dfs_pulse`, `mt7915_dfs_pattern`, and `mt7915_dfs_radar_spec`.

Dependencies: `mt76_connac2_mac.h` for broader descriptor definitions.

Integration role: provides the local ABI for interpreting firmware TX-free/TXS payloads and storing radar threshold tables used by DFS init.

Risks: bitfield definitions must exactly match hardware/firmware formats; `mt7915_dfs_pattern` is packed and used as an MCU-facing binary layout.

Study notes: this header is small but essential when reading `mac.c` packet completion and radar-detector setup paths.
