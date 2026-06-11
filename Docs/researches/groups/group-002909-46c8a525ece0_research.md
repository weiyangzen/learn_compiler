## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/sar.c`
- Purpose: implements SAR transmit-power limiting and TAS (dynamic antenna/power state adjustment) for `rtw89`, with two SAR sources: cfg80211 “common” SAR and ACPI-provided SAR.
- Important symbols: `rtw89_query_sar()`, `rtw89_ops_set_sar_specs()`, `rtw89_sar_init()`, `rtw89_sar_track()`, `rtw89_tas_reset()`, `rtw89_tas_scan()`, `rtw89_tas_chanctx_cb()`. `rtw89_sar_handlers[]` abstracts source-specific query logic and scaling factors.
- Configuration/data model: common SAR uses `rtw89_common_sar_freq_ranges[]` and `rtw89_sar_capa`; ACPI SAR uses per-table/per-regd/per-path entries and optional `downgrade_2tx`. TAS constants are encoded in quarter-dBm units via `RTW89_TAS_*`.
- Dependencies: ACPI helpers (`rtw89_acpi_*`), region lookup (`rtw89_regd_get()`), channel helpers (`rtw89_chan_get()`, `rtw89_get_6ghz_span()`), tx power reprogramming (`rtw89_core_set_chip_txpwr()`), firmware TAS trigger, and dB/linear conversions from `util.c`.
- Integration role: feeds final per-channel SAR value to MAC units through `rtw89_query_sar()`, applies user SAR via cfg80211 op, initializes ACPI SAR at bring-up, and periodically tracks ACPI/TAS changes to reprogram chip tx power.
- Risks: heavy dependence on correct frequency-to-subband mapping, especially 6 GHz span edge cases; common SAR overrides ACPI by design; ACPI path-specific logic changes min/max behavior when `support_sar_by_ant`; most paths assume `wiphy` lock is held.
- Study notes: TAS is effectively a small state machine (`DPR_OFF`, `DPR_ON`, `STATIC_SAR`) driven by rolling TX-power and TX-ratio history; the unit conversions between SAR factor, TAS factor, and MAC factor are central to correctness.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/sar.h`
- Purpose: public SAR/TAS interface for the driver.
- Important symbols: `struct rtw89_sar_parm` carries frequency, TX-chain count, and optional forced RF path; `struct rtw89_sar_handler` defines a SAR source backend.
- Exposed API: query/print helpers, cfg80211 SAR setter, TAS reset/scan/channel-context hooks, firmware timer control, init/track entry points, plus exported `rtw89_sar_capa`.
- Dependencies: `core.h` types, cfg80211 SAR structs, and the source-specific implementations in `sar.c`.
- Integration role: this is the contract used by other `rtw89` modules to obtain tx-power limits and notify SAR/TAS lifecycle changes.
- Study notes: `RTW89_SAR_TXPWR_MAC_MAX/MIN` define the clamped MAC-facing range; actual source units may differ and are normalized by the handler callbacks.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ser.c`
- Purpose: implements SER (system error recovery) for `rtw89` as an event-driven recovery state machine with L1 and L2 reset paths.
- Important symbols: `enum ser_evt`, `enum ser_state`, `ser_state_run()`, `ser_state_goto()`, `rtw89_ser_notify()`, `rtw89_ser_recfg_done()`, `rtw89_ser_init()/deinit()`. State handlers are `ser_idle_st_hdl`, `ser_l1_reset_pre_st_hdl`, `ser_reset_trx_st_hdl`, `ser_do_hci_st_hdl`, `ser_l2_reset_st_hdl`.
- Core-dump path: `RTW89_DEF_SER_CD_TYPE` defines packed dump records for reserved PLE data and FW backtrace; `rtw89_ser_cd_prep()/send()/free()` and `rtw89_ser_fw_backtrace_dump()` build and emit a devcoredump payload.
- Dependencies: HCI reset/recovery hooks, MAC error-status setters, CAM and station cleanup, firmware/general-packet cleanup, workqueues/delayed work, devcoredump framework.
- Integration role: consumes firmware/MAC error codes in `rtw89_ser_notify()`, serializes recovery events through a private message queue, coordinates driver/HAL quiesce-resume, and restarts hardware on L2 reset.
- Risks: recovery correctness depends on matching firmware error sequencing (`M0`/`M1`/`M3`/`M5`), alarm timeout handling, and careful ordering of queue stop, DMA stop, HCI reset, and vif/CAM teardown. `SER_EV_L0_RESET` is recognized but not handled by state handlers here.
- Study notes: the state machine is explicit and compact; L1 tries a lighter DMA/HCI recovery, while L2 captures diagnostics, clears MAC binding state, stops core state, and forces `ieee80211_restart_hw()`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ser.h`
- Purpose: public SER interface.
- Important symbols: `rtw89_ser_init()`, `rtw89_ser_deinit()`, `rtw89_ser_notify()`, `rtw89_ser_recfg_done()`.
- Dependencies: only `core.h` at the interface level; implementation details stay in `ser.c`.
- Integration role: lets the rest of `rtw89` initialize recovery, forward hardware error notifications, and signal completion of L2 reconfiguration.
- Study notes: the header intentionally exposes only lifecycle and notification entry points, not the internal state machine.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/txrx.h`
- Purpose: descriptor-layout and rate-field definition header for TX/RX on multiple chip generations, including AX-era and BE-era formats.
- Important symbols/configuration: large sets of `GENMASK`/`BIT` constants for TXWD body/info dwords and RXD dwords; inline parsers `rtw89_get_data_rate_mode()`, `rtw89_get_data_ht_mcs()`, `rtw89_get_data_mcs()`, `rtw89_get_data_nss()`, and queue selectors `rtw89_core_get_qsel()`, `rtw89_core_get_qsel_mgmt()`, `rtw89_core_get_tid_indicate()`.
- ABI/binary relevance: this file codifies on-wire/on-DMA descriptor bit layouts and several packed report structures (`rtw89_rxinfo`, `rtw89_phy_sts_hdr`, `rtw89_phy_sts_ie00`, `..._v2`, etc.). These definitions must exactly match hardware/firmware expectations.
- Dependencies: relies on `debug.h` for warnings and on chip generation fields in `rtw89_dev->chip`.
- Integration role: shared low-level vocabulary for HCI backends, RX parsers, TX descriptor builders, and PHY status decoders.
- Risks: overlapping versioned masks and reused field names make generation-specific misuse easy; many inline helpers branch on `chip_gen == RTW89_CHIP_BE`, so callers must pass the correct device context.
- Study notes: the most important divide is “legacy/AX-style” vs “BE/V1-style” descriptor encoding; the queue enums also anchor HCI implementations such as USB.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/usb.c`
- Purpose: USB HCI backend for `rtw89`, covering register access, TX/RX URB handling, endpoint discovery, and probe/disconnect flow.
- Important symbols: `rtw89_usb_vendorreq()` for control transfers, `rtw89_usb_ops_{read,write}{8,16,32}()`, `rtw89_usb_ops_tx_write()`, `rtw89_usb_ops_tx_kick_off()`, RX worker/resubmit path, `rtw89_usb_probe()`, `rtw89_usb_disconnect()`, and `rtw89_usb_ops` vtable.
- Dependencies: Linux USB core, `txrx.h` descriptor definitions, chip callbacks like `rtw89_chip_fill_txdesc*()`, core RX/TX-report helpers, and generic HCI operation slots consumed by the common core.
- Integration role: installs itself as `rtwdev->hci.ops`, chooses DLE type from USB speed, performs MAC pre/post init quirks, allocates RX/TX resources, and connects bulk pipes to `rtw89_core_rx()` and tx-status completion.
- Implementation details: TX queues are per DMA channel and bounded by `RTW89_USB_MAX_TX_URBS_PER_CH`; RX uses reusable SKB pools plus a BH/per-CPU workqueue to parse possibly aggregated USB frames using chip-provided RX descriptor parsing.
- Risks: unplug/error handling is distributed via `RTW89_FLAG_UNPLUGGED` and `continual_io_error`; RX parsing trusts `desc_info.offset/rxd_len/pkt_size` enough to slice aggregated buffers; many HCI ops remain `NULL`, so common code must tolerate a USB-minimal backend.
- Study notes: special cases worth reading closely are CMAC register reads via `rtw89_usb_read_cmac()`, the “avoid multiple of 512” firmware-command padding rule, and generation-specific RX aggregation register programming.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/usb.h`
- Purpose: USB-private definitions for the `rtw89` USB transport.
- Important symbols/configuration: vendor request codes, RX/TX queue sizing constants, USB RX aggregation register offsets/masks, `RTW89_USB_MAX_TX_URBS_PER_CH`, and structs `rtw89_usb_info`, `rtw89_usb_rx_ctrl_block`, `rtw89_usb_tx_ctrl_block`, `rtw89_usb`.
- ABI/tooling relevance: `rtw89_usb_info` is the per-chip register/endpoint mapping contract consumed by `usb.c`; `bulkout_id[RTW89_DMA_CH_NUM]` ties DMA channels to physical USB endpoints.
- Dependencies: includes `txrx.h` for channel counts and descriptor-channel enums.
- Integration role: provides the private HCI state layout stored in `rtwdev->priv` and the chip-specific knobs used by probe/init paths.
- Risks: queue counts, endpoint maxima, and alignment constants directly affect memory use and receive parsing behavior.
- Study notes: `rtw89_usb_priv()` is the standard accessor; this header defines the shape of the entire USB backend state machine.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/util.c`
- Purpose: numeric helpers for dB/linear-power conversion plus a small buffer-truncation utility.
- Important symbols: `db_invert_table[]`, `rtw89_linear_to_db_quarter()`, `rtw89_linear_to_db()`, `rtw89_db_quarter_to_linear()`, `rtw89_db_to_linear()`, `rtw89_might_trailing_ellipsis()`.
- Implementation details: conversions use a precomputed lookup table indexed in quarter-dBm units over a bounded range and binary search with nearest-neighbor rounding.
- Dependencies: exported functions are used by SAR/TAS and likely other RF/power code; only local header dependency is `util.h`.
- Integration role: centralizes dB math without floating point, which is important in kernel code and for TAS’s rolling power calculations.
- Risks: table bounds define the supported range; callers outside `[-41.25, 96] dBm` are clamped on the reverse conversion path.
- Study notes: `rtw89_might_trailing_ellipsis()` only overwrites the tail when the caller has fully or nearly fully consumed the buffer, so it is meant as a post-formatting hint rather than safe string building.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/util.h`
- Purpose: small shared helpers and bitfield definitions used across `rtw89`.
- Important symbols: PN masks (`RTW89_KEY_PN_*`), interface-iteration macros, `rtw89_rtwvif_in_list()`, signed division helpers, `ether_addr_copy_mask()`, `ccmp_hdr2pn()`, and the exported dB conversion prototypes.
- Dependencies: `core.h` for driver types/macros and mac80211 helpers for vif iteration.
- Integration role: provides common utility glue for list-safe vif handling, encryption PN extraction, and small math helpers.
- Risks: comments note subtle signed-division behavior; callers should respect the documented divisor limit for `s32_div_u32_round_down()`.
- Study notes: `rtw89_for_each_rtwvif` explicitly assumes the `wiphy` mutex is held, which matters for code paths like SAR/WoW iteration.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/wow.c`
- Purpose: implements WoWLAN suspend/resume, wake-pattern programming, key/PN synchronization, GTK rekey handling, PNO offload, and firmware swap between normal and WoW images.
- Important symbols: `rtw89_wow_suspend()`, `rtw89_wow_resume()`, `rtw89_wow_enable()/disable()`, `rtw89_wow_fw_start()/stop()`, `rtw89_wow_swap_fw()`, pattern helpers, AOAC report retrieval/update helpers, and PN/IV conversion routines.
- Key logic: `_pn_to_iv()`/`_iv_to_pn()` and their RX/TX wrappers bridge mac80211 key sequence state with firmware IV formats for TKIP/CCMP/GCMP/PMF; `rtw89_wow_construct_key_info()` packages this into WoW key material.
- Dependencies: deep coupling to firmware H2C/C2H APIs, CAM programming, mac power-save helpers, mac80211 GTK rekey APIs, HCI control hooks, general packet offload, scan offload, and chip-specific MAC ops.
- Integration role: orchestrates the full WoW transition sequence: choose a suitable station/no-link vif, collect wakeup settings and patterns, optionally swap firmware, configure firmware wake logic, move device into/from PS, and restore RX/TX/key state on resume.
- Risks: many steps are order-sensitive, especially around disabling/enabling TRX, swapping firmware, reading AOAC report before RX is live, and synchronizing GTK/IGTK state. Pattern translation from Ethernet masks to hardware 802.11/LLC-relative matching is nontrivial and easy to misunderstand.
- Study notes: the file naturally splits into three areas: crypto/key synchronization, pattern/wakeup setup, and suspend/resume orchestration. The PNO path is distinct from the connected WoW path.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/wow.h`
- Purpose: WoWLAN-related constants, small structs, inline helpers, and public suspend/resume entry points.
- Important symbols: TKIP/IGTK PN masks, `enum rtw89_wake_reason`, `enum rtw89_fw_alg`, RSN IE parsing structs, `struct rtw89_cipher_info`, `struct rtw89_set_key_info_iter_data`, `rtw89_wow_get_sec_hdr_len()`, and `rtw89_wow_parse_akm()`.
- Configuration: most functionality is behind `#ifdef CONFIG_PM`; without PM enabled the parse helper becomes a no-op and suspend/resume APIs are absent.
- Dependencies: relies on `rtw89_dev->wow` state and chip ID checks; implementation lives in `wow.c`.
- Integration role: lightweight interface layer between the core driver and WoW-specific code, with a few protocol-format definitions used during key handling.
- Risks: `rtw89_wow_get_sec_hdr_len()` hardcodes special handling to specific chip families and selected firmware algorithms.
- Study notes: the packed `rtw89_rsn_ie` definition matters for `__rtw89_wow_parse_akm()`; this header is mostly protocol constants plus PM-gated entry points.

## `sources/bpf-next/drivers/net/wireless/rsi/Kconfig`
- Purpose: Kconfig menu for Redpine/RSI wireless drivers.
- Important configuration: top-level vendor gate `WLAN_VENDOR_RSI`; main driver `RSI_91X`; optional `RSI_DEBUGFS`; bus backends `RSI_SDIO` and `RSI_USB`; coexistence option `RSI_COEX` with BT dependency and module/built-in constraint.
- Dependencies: requires `MAC80211` for the main driver; SDIO depends on `MMC`; USB depends on `USB`; coexistence depends on `BT`.
- Integration role: controls which compilation units from the RSI subtree are built and whether BT coexistence/debugfs code is included.
- Risks/study notes: `RSI_91X` help text says “1x1 devices”; `RSI_COEX` uses `select BT_HCIRSI if RSI_COEX`; the `!(BT=m && RSI_91X=y)` constraint prevents an invalid built-in/module combination.

## `sources/bpf-next/drivers/net/wireless/rsi/Makefile`
- Purpose: build composition for the RSI driver family.
- Important configuration: `rsi_91x` core module is composed from main/core/mac80211/mgmt/hal/ps objects, with conditional inclusion of coexistence and debugfs objects; separate `rsi_usb` and `rsi_sdio` bus modules wrap their bus-specific sources.
- Dependencies: driven by `CONFIG_RSI_91X`, `CONFIG_RSI_SDIO`, `CONFIG_RSI_USB`, `CONFIG_RSI_COEX`, `CONFIG_RSI_DEBUGFS`.
- Integration role: maps the Kconfig matrix into actual object linkage, splitting common logic from bus transport modules.
- Study notes: the bus objects depend on the common `rsi_91x` object rather than replacing it; coexistence/debugfs are built into the common core.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_coex.c`
- Purpose: simple WLAN/BT coexistence transmit scheduler and common-packet receive hook for RSI devices.
- Important symbols: `rsi_coex_send_pkt()`, `rsi_coex_recv_pkt()`, `rsi_coex_attach()`, `rsi_coex_detach()`, scheduler thread helpers, and `rsi_map_coex_q()`.
- Implementation details: packets are mapped into coexistence queues; BT queue traffic is deferred to a dedicated thread/event loop, while common/WLAN traffic is either dropped on iface-down or sent immediately to management/data paths.
- Dependencies: RSI thread/event utilities, HAL send functions, management receive handling, and queue definitions from coexistence headers.
- Integration role: optional layer inserted when `CONFIG_RSI_COEX` and a compatible runtime mode are enabled; `rsi_91x_core.c` routes WLAN packets through it when `coex_mode > 1`.
- Risks: `rsi_coex_determine_coex_q()` overwrites the selected queue in fixed order, so WLAN has highest priority and COMMON lowest; `rsi_coex_sched_tx_pkts()` only actively services `RSI_COEX_Q_BT` in the visible code.
- Study notes: this is a narrow coexistence shim, not a full cross-technology arbiter; the thread exists mainly to serialize deferred BT sends.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_core.c`
- Purpose: RSI core transmit scheduling and packet queuing, including WMM-style weighted contention and mac80211 TX entry handling.
- Important symbols: `rsi_core_qos_processor()`, `rsi_core_xmit()`, queue helpers, `rsi_find_sta()`, `rsi_get_vif()`, and the backoff/weight functions `rsi_determine_min_weight_queue()`, `rsi_recalculate_weights()`, `rsi_get_num_pkts_dequeue()`, `rsi_core_determine_hal_queue()`.
- Implementation details: management/beacon queues preempt data; data queues use per-queue weights and contention flags, with TXOP-based burst sizing for VO/VI. `rsi_core_xmit()` classifies frames, fills driver-private TX metadata, may start BA sessions, and enqueues into software queues.
- Dependencies: descriptor preparation and send routines from `rsi_91x_hal.c`, coexistence wrapper, mac80211 queue/BA APIs, and RSI common state.
- Integration role: central TX scheduler between mac80211 and the lower bus/HAL layers, controlling queue stop/wake behavior and host-side fairness.
- Risks: correctness depends on shared queue state and `tx_lock`; queue-stop/watermark behavior is manual; TX is blocked entirely when WoWLAN is enabled or FSM is not `FSM_MAC_INIT_DONE`.
- Study notes: this file is the best place to understand RSI host-side QoS policy; the packet path is `mac80211 -> rsi_core_xmit -> software queue -> rsi_core_qos_processor -> HAL/bus send`.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_debugfs.c`
- Purpose: debugfs diagnostics for RSI driver state, versioning, SDIO stats, and runtime debug-zone control.
- Important symbols: seq-file readers/openers for `version`, `stats`, `debug_zone`, `sdio_stats`; `rsi_init_dbgfs()` and `rsi_remove_dbgfs()`.
- Configuration: built only when `CONFIG_RSI_DEBUGFS` is enabled; the file list is statically described by `dev_debugfs_files[]`.
- Dependencies: debugfs, seq_file, RSI common/adapter state, and SDIO-private stats structures.
- Integration role: exposes driver internals for debugging and support without affecting the datapath.
- Risks: `debug_zone` is writable and directly updates global `rsi_zone_enabled`; the implementation assumes `adapter->num_debugfs_entries` matches the static array length supplied elsewhere.
- Study notes: the status output emphasizes FSM state and per-queue TX counters, which complements the queueing logic in `rsi_91x_core.c`.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_hal.c`
- Purpose: RSI HAL/firmware-loader and descriptor-preparation layer, spanning packet framing, beacon generation, bootloader command flow, and firmware download for 9113/9116 devices.
- Important symbols: TX path helpers `rsi_prepare_mgmt_desc()`, `rsi_prepare_data_desc()`, `rsi_send_{mgmt,data,bt}_pkt()`, `rsi_prepare_beacon()`, bus wrapper `rsi_send_pkt_to_bus()`, and firmware-loader path `rsi_hal_device_init()` plus many `bl_*` helpers.
- Firmware/configuration: hardcoded firmware metadata tables select image names by `coex_mode`; 9113 uses flash/QSPI upgrade logic with ping/pong buffers and CRC checks, while 9116 loads TA firmware into RAM and optionally parses a bootloader chunk table.
- Dependencies: firmware API, Bluetooth headers, host-interface ops (`master_reg_read/write`, `load_data_master_write`, etc.), management/common state, SDIO-specific access conventions, and mac80211 frame helpers.
- Integration role: sits directly below the core queueing path, turns mac80211 packets into device-specific frame descriptors, and performs early device bring-up by loading firmware and advancing FSM state.
- Risks: many transport- and device-specific magic addresses/constants are baked in; headroom/alignment handling is manual in descriptor builders; bootloader flows use polling/timers and are sensitive to register protocol mismatches or bad firmware images.
- Study notes: this file mixes two concerns: runtime packet formatting and boot-time firmware loading. The firmware-loader portion is the most hardware-specific and easiest place for bring-up failures.
