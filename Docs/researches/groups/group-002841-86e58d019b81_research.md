## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mac.c`
- Purpose: SDIO-side interrupt control and reset/recovery for MT7921, covering WFSYS reset, bus health checks, and full MAC reset sequencing.
- Important symbols/deps: `mt7921s_enable_irq()`/`mt7921s_disable_irq()` toggle `MCR_WHLPCR`; `mt7921s_wfsys_reset()` flips `WF_WHOLE_PATH_RSTB`/`WF_SDIO_WF_PATH_RSTB`, polls `WF_RST_DONE`, then re-establishes PM ownership and patch state; `mt7921s_init_reset()` and `mt7921s_mac_reset()` drain MCU queues, stop `mt76` workers, disable IRQs, reset, then re-enable workers and rerun firmware/mac init.
- Integration/risk/study: This is the SDIO HIF recovery path that coordinates MMC/SDIO host access with `mt76` worker state. `mt7921s_card_reset()` uses global `msdio` plus global work item `sdio_reset_work`, so multi-device behavior is worth auditing, and the reset paths rely on fixed sleeps/timeouts rather than richer error recovery.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mcu.c`
- Purpose: SDIO transport implementation for MCU messaging and firmware/driver ownership handoff.
- Important symbols/deps: `mt7921s_mcu_send_message()` fills MCU frames, adds the shared USB/SDIO header, 4-byte pads payloads, and enqueues to `mdev->q_mcu[MT_MCUQ_WM]`; `mt7921s_mcu_init()` installs `mt76_mcu_ops` and runs firmware; `mt7921s_mcu_drv_pmctrl()`/`mt7921s_mcu_fw_pmctrl()` use `readx_poll_timeout()` over PCR/mailbox state to move between driver-own and firmware-own.
- Integration/risk/study: This file is the SDIO-specific bridge between shared mt76/connac MCU logic and SDIO queueing/PM registers. It explicitly returns `-EBUSY` when `fw_assert` is set to avoid wedging the common workqueue, and the ownership handshake is timeout-sensitive.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/testmode.c`
- Purpose: nl80211 testmode command/dump handling for MT7921 RF test operations.
- Important symbols/deps: Local attrs are `MT7921_TM_ATTR_SET/QUERY/RSP`; `mt7921_tm_set()` switches between normal/testmode, disables runtime PM before entering testmode, and sends `MCU_CE_CMD(TEST_CTRL)`; `mt7921_tm_query()` sends the same command and unmarshals `mt7921_rftest_evt`.
- Integration/risk/study: The entry points `mt7921_testmode_cmd()` and `mt7921_testmode_dump()` require the device to be running and monitor mode enabled. Visible behavior is intentionally narrow: command path only accepts nested `SET`, dump path only accepts nested `QUERY`, and everything else returns `-EINVAL`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/usb.c`
- Purpose: USB transport driver for MT7921U, including device match table, probe/remove hooks, MCU transport, reset flow, and suspend/resume.
- Important symbols/deps: `mt7921u_mcu_send_message()` selects a USB endpoint based on command type and transmits via `mt76u_bulk_msg()`; `mt7921u_probe()` allocates the `mt76` device, installs USB/MMIO-style ops, powers on, allocates MCU/data queues, initializes DMA, and registers the device; `mt7921u_mac_reset()` stops RX/TX, resets WFSYS, reruns firmware/eeprom/mac init, and restarts.
- Integration/risk/study: This is the USB HIF wiring layer that binds shared `mt7921` logic to `mt76u` helpers and exported `mt792xu_*` routines. Probe does a `usb_reset_device()`, and resume uses a small polling loop over firmware suspend bits before deciding whether DMA reinit is needed.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/Kconfig`
- Purpose: Kconfig surface for MT7925 common, PCIe, and USB driver variants.
- Important symbols/config: `MT7925_COMMON` selects `MT792x_LIB` and `WANT_DEV_COREDUMP`; `MT7925E` depends on `MAC80211` and `PCI`; `MT7925U` depends on `MAC80211` and `USB` and additionally selects `MT792x_USB`.
- Integration/risk/study: This file is the build-time gate for the MT7925 subtree. The help text explicitly positions MT7925 as 802.11be, 2x2, 160 MHz hardware, which matches later EHT/MLO-oriented code.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/Makefile`
- Purpose: Build composition for MT7925 common code and per-bus frontends.
- Important symbols/config: `mt7925-common-y := mac.o mcu.o regd.o main.o init.o debugfs.o`; `testmode.o` is added only under `CONFIG_NL80211_TESTMODE`; `mt7925e-y` is PCI-specific and `mt7925u-y` is just `usb.o`.
- Integration/risk/study: The split makes `main.c`, `mac.c`, and `mcu.c` the shared core, while transport files stay thin. Testmode is intentionally optional at build time.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/debugfs.c`
- Purpose: MT7925 debugfs controls for register access, firmware logging, queue stats, tx power dumps, PM toggles, and manual reset.
- Important symbols/deps: `mt7925_reg_get/set()` tunnel register access through `mt7925_mcu_regval()`; `mt7925_txpwr()` formats a large `mt7925_txpwr` table pulled by `mt7925_get_txpwr_info()`; `mt7925_pm_set()`, `mt7925_deep_sleep_set()`, and `mt7925_chip_reset()` expose PM and reset controls, with USB explicitly rejected for PM/deep-sleep knobs.
- Integration/risk/study: `mt7925_init_debugfs()` is called after device registration and wires these fops into the common `mt76` debugfs directory. The reset/debug knobs directly affect firmware/chip state, so they are operator-facing escape hatches rather than passive diagnostics.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/init.c`
- Purpose: Core hardware bring-up and deferred device registration for MT7925.
- Important symbols/deps: `mt7925_mac_init()` programs RX length/de-aggregation, clears WTBL admission counters, initializes both bands, and seeds fixed basic-rate tables; `mt7925_init_hardware()` retries MCU/EEPROM/MAC init with `mt792x_init_reset()` on failure; `mt7925_register_device()` initializes workers, PM state, wiphy capabilities, queues `init_work`, and `mt7925_init_work()` completes firmware registration, debugfs, thermal, and deep-sleep setup.
- Integration/risk/study: This file turns a transport-probed `mt792x_dev` into a registered mac80211 device through deferred work. Visible oddity worth checking: `sband_2g.sband.ht_cap.ampdu_density` is assigned twice in succession while the nearby 5 GHz block does not get a matching density write.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mac.c`
- Purpose: Main MT7925 datapath and recovery implementation: WTBL access, RX parsing, TXWI generation, TX status/free handling, reset/coredump work, and USB/SDIO framing helpers.
- Important symbols/deps: `mt7925_mac_fill_rx()` is the central RX parser, decoding RXD groups, decryption metadata, AMSDU state, header-translation cases, radiotap HE/EHT info, and QoS sequencing; `mt7925_mac_write_txwi()` plus the `_8023/_80211` helpers build hardware TX descriptors; `mt7925_mac_tx_free()`, `mt7925_mac_add_txs()`, and `mt7925_mac_sta_poll()` reconcile firmware TX completion with mac80211 airtime/rate accounting; reset/coredump handling lives in `mt7925_mac_reset_work()` and `mt7925_coredump_work()`.
- Integration/risk/study: This is the shared low-level MAC layer used by the core and by USB/SDIO frontends via exported helpers like `mt7925_queue_rx_skb()` and `mt7925_usb_sdio_tx_prepare_skb()`. Risk is concentrated in dense packet/TLV parsing, RCU-backed WCID/link lifetime, and subtle unwind paths such as the explicit host-only MLO rollback helper.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mac.h`
- Purpose: Small MT7925 MAC header with WTBL layout constants and one helper.
- Important symbols/config: Defines `MT_WTBL_TXRX_CAP_RATE_OFFSET`, `MT_WTBL_TXRX_RATE_G2_HE`, `MT_WTBL_TXRX_RATE_G2`, and `MT_WTBL_AC0_CTT_OFFSET`; `mt7925_mac_wtbl_lmac_addr()` selects the WTBL group via `MT_WTBLON_TOP_WDUCR` and returns the LMAC offset.
- Integration/risk/study: The helper has a side effect before returning an address, so callers implicitly program WTBL window state on every lookup.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/main.c`
- Purpose: High-level mac80211-facing driver logic for MT7925: capability advertisement, interface/STA/link lifecycle, PM, ROC, scanning, CSA, channel-context management, and the exported `ieee80211_ops`.
- Important symbols/deps: `mt7925_init_he_caps()`/`mt7925_init_eht_caps()`/`mt7925_init_mlo_caps()` advertise PHY features; `mt7925_mac_link_bss_add()`, `mt7925_mac_link_sta_add()`, `mt7925_mac_sta_add_links()/remove_links()`, and `mt7925_change_vif_links()/change_sta_links()` implement MLO-aware interface and station management; `mt7925_ops` binds everything into mac80211, including scan, ROC, SAR, PM, and channel-switch hooks.
- Integration/risk/study: This file is the policy/control-plane glue above `mac.c` and `mcu.c`. The heaviest audit surface is MLO state management: multiple paths allocate/free per-link `mconf`/`mlink` objects under RCU, synchronize ROC/channel context, and manually unwind partial failures.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mcu.c`
- Purpose: Firmware protocol layer for MT7925, spanning MCU framing, response parsing, unsolicited event dispatch, firmware loading, regulatory/CLC setup, STA/BSS TLV builders, scan/ROC, PM/WoW, txpower, rxfilter, and assorted control commands.
- Important symbols/deps: `mt7925_mcu_parse_response()` and `mt7925_mcu_fill_message()` define the request/response contract; `mt7925_run_firmware()` loads firmware, queries NIC capability, loads CLC data, marks MCU running, and enables firmware log forwarding; large families of helpers build TLV-based commands for station records, BSS info, scan requests, ROC, power limits, deep sleep, beacon offload, and RSSI monitoring; `mt7925_mcu_rx_event()` demuxes unsolicited events into scan, ROC, TX done, coredump, HIF control, and debug log handlers.
- Integration/risk/study: This is the central firmware ABI implementation that the rest of the driver calls into. The highest-risk areas are variable-length TLV parsing plus heavy `skb_pull()` offset arithmetic, firmware-dependent async state transitions, and large request builders whose lengths and field ordering must stay aligned with `mcu.h`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mcu.h`
- Purpose: MCU protocol definitions for MT7925: wire structs, enums, TLVs, helper macros, buffer-size constants, and public function prototypes.
- Important symbols/config: Defines `mt7925_mcu_rxd`, `mt7925_mcu_uni_event`, scan/ROC/BSS/STA TLVs, txpower and WoW payloads, `MT7925_STA_UPDATE_MAX_SIZE`, `MT7925_BSS_UPDATE_MAX_SIZE`, and `MT_CONNAC3_SKU_POWER_LIMIT`; `mt7925_mcu_get_cipher()` maps cfg80211 cipher IDs into firmware cipher enums.
- Integration/risk/study: This header is the ABI map for `mcu.c` and for any caller constructing or parsing MT7925 firmware messages. The size macros and packed struct layouts are especially important because the implementation in `mcu.c` assumes them directly.
