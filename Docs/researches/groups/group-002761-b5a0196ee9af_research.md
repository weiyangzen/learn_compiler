## `sources/bpf-next/drivers/net/wireless/ath/ath9k/dynack.h`
- Purpose: declaration-only interface for ath9k “dynamic ACK timeout” support, centered on timestamp ring buffers for matching TX status and ACK RX timing.
- Important symbols: `ATH_DYN_BUF` fixed ring size; `ath_dyn_rxbuf`, `ath_dyn_txbuf`, `ath_dynack`; `ts_info` and `haddr_pair` are the per-entry correlation payloads.
- Configuration: `CONFIG_ATH9K_DYNACK` gates the real API; otherwise all hooks become no-op inline stubs.
- Dependencies: forward-declares `ath_hw`/`ath_node`, but exported APIs also depend on `sk_buff`, `ath_tx_status`, and `ieee80211_sta` types from surrounding driver/mac80211 headers.
- Integration role: a per-HW state block with `nodes` list and `qlock`, intended to be called from RX/TX datapath sampling points.
- Risks/study notes: only data layout and hooks are visible here; actual timeout computation and node-list lifecycle live elsewhere. Ring size is small and fixed, so overwrite behavior matters in implementation.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom.c`
- Purpose: shared EEPROM/NVRAM helper layer used by all ath9k EEPROM backends.
- Important symbols: analog register helpers `ath9k_hw_analog_shift_regwrite/rmw`; interpolation helpers `ath9k_hw_interpolate`, `ath9k_hw_get_lower_upper_index`; storage readers `ath9k_hw_nvram_read*`; validation helpers `ath9k_hw_nvram_swap_data`, `*_validate_checksum`, `*_check_version`; power-table helpers like `ath9k_hw_fill_vpd_table`, `ath9k_hw_get_*target_powers`, `ath9k_hw_get_gain_boundaries_pdadcs`.
- Dependencies: `hw.h` macros and register accessors (`REG_*`, `AR_SREV_*`, `ath9k_hw_common`, `ath_dbg/err/info`), plus EEPROM ops selected via `ah->eep_ops`.
- Integration role: common math, endianness handling, bus-backed EEPROM reads, and calibration-table construction that backend files (`eeprom_def.c`, `eeprom_4k.c`, `eeprom_9287.c`) reuse.
- Risks: dense calibration logic is highly revision-dependent and uses a `void *` dataset cast to multiple struct layouts; `ath9k_hw_get_gain_boundaries_pdadcs` uses function-static buffers, so reentrancy/concurrency would be fragile if callers were not serialized.
- Study notes: `ath9k_hw_eeprom_init()` is the dispatch point selecting backend ops by silicon revision.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom.h`
- Purpose: master EEPROM ABI/header for ath9k: constants, packed on-flash/on-NVRAM layouts, enum keys, and the `eeprom_ops` backend vtable.
- Important symbols: EEPROM magic/version constants; band/power/calibration size constants; packed structs `base_eep_header`, `modal_eep_header`, `ar5416_eeprom_def`, `ar5416_eeprom_4k`, `ar9287_eeprom`; `enum eeprom_param`; `struct eeprom_ops`.
- Dependencies: includes `../ath.h`, `cfg80211`, and `ar9003_eeprom.h`; all layouts are kernel-endian aware via `__le16/__le32`, `__packed`, and swap macros.
- Integration role: shared contract between generic EEPROM code and chipset-specific implementations, and a binary-layout definition for raw EEPROM blobs.
- Risks: many macros assume surrounding local identifiers, e.g. `EEP_RFSILENT_GPIO_SEL` references `ah`; there is also a duplicated `extern const struct eeprom_ops eep_ar9287_ops;` declaration.
- Study notes: modal header array indexing is convention-sensitive (`IS_CHAN_2GHZ(chan)` is used directly as an index in other files), so 5 GHz vs 2 GHz ordering must be read carefully.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_4k.c`
- Purpose: EEPROM backend for AR5416 4K-style single-chain devices.
- Important symbols: `SIZE_EEPROM_4K`; fill paths `__ath9k_hw_4k_fill_eeprom` and USB variant; validators `ath9k_hw_4k_check_eeprom`; backend queries `ath9k_hw_4k_get_eeprom`; power programming via `ath9k_hw_set_4k_power_cal_table`, `ath9k_hw_set_4k_power_per_rate_table`, `ath9k_hw_4k_set_txpower`; board programming via `ath9k_hw_4k_set_board_values`; exported ops `eep_4k_ops`.
- Dependencies: generic helpers from `eeprom.c`, hardware register macros from `hw.h`/`ar9002_phy.h`, USB-vs-non-USB bus type checks, and ath common logging.
- Integration role: plugs into `ah->eep_ops` for AR9285/AR9271-class parts, translating EEPROM content into PHY/RF register programming and per-rate TX power limits.
- Risks: heavy dependence on EEPROM minor revision branches and analog-shift writes; board-value programming contains many per-revision bias-field mappings that are easy to regress.
- Study notes: antenna diversity, PDADC tables, and BB desired-scale programming are the distinctive 4K-specific flows.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_9287.c`
- Purpose: EEPROM backend for AR9287-format devices, including open-loop power control support.
- Important symbols: `SIZE_EEPROM_AR9287`; fill/check/get helpers; open-loop helpers `ar9287_eeprom_get_tx_gain_index` and `ar9287_eeprom_olpc_set_pdadcs`; TX power pipeline `ath9k_hw_set_ar9287_power_cal_table`, `ath9k_hw_set_ar9287_power_per_rate_table`, `ath9k_hw_ar9287_set_txpower`; board programming `ath9k_hw_ar9287_set_board_values`; exported `eep_ar9287_ops`.
- Dependencies: same generic EEPROM helpers plus AR9287-specific register fields in `ar9002_phy.h`; uses `EEP_OL_PWRCTRL` to switch between open-loop and closed-loop calibration behavior.
- Integration role: revision-specific implementation of `eeprom_ops` used when `ath9k_hw_eeprom_init()` selects AR9287 silicon.
- Risks: dual calibration modes materially change PDADC programming path; `pwrTableOffset` shifting mutates PDADC tables in place and is easy to mishandle.
- Study notes: unlike the 4K backend, this path supports two chains and mixes HTC/USB EEPROM start locations.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_def.c`
- Purpose: default/full EEPROM backend for classic AR5416/AR9280-family devices, including 2 GHz and 5 GHz modal data.
- Important symbols: fill/check/get helpers; open-loop calibration helpers `ath9k_get_txgain_index` and `ath9k_olc_get_pdadcs`; gain-boundary adjustment helpers `ath9k_change_gain_boundary_setting` and `ath9k_adjust_pdadc_values`; main programming functions `ath9k_hw_set_def_power_cal_table`, `ath9k_hw_set_def_power_per_rate_table`, `ath9k_hw_def_set_txpower`, `ath9k_hw_def_set_board_values`, `ath9k_hw_def_set_addac`; exported `eep_def_ops`.
- Dependencies: generic EEPROM math, `hw.h`, `ar9002_phy.h`, silicon revision macros, and a broad set of PHY/RF register definitions.
- Integration role: primary EEPROM implementation for non-4K/non-9287 pre-AR9300 chips; programs modal RF settings, per-rate powers, and optional ADDAC tables.
- Risks: band/modal index conventions are subtle; chain-offset remapping for mask `5` and many revision guards make this a high-regression area. `need_an_top2_fixup` and USB-specific `xpaBiasLvl` overrides show board-specific quirks.
- Study notes: this is the richest backend and the best place to study the full ath9k EEPROM-to-register flow.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/gpio.c`
- Purpose: non-HTC ath9k GPIO-adjacent features: LED control, rfkill polling, and Bluetooth coexistence timers/workflows.
- Important symbols: LED helpers `ath_fill_led_pin`, `ath_init_leds`, `ath_deinit_leds`; rfkill helpers `ath_is_rfkill_set`, `ath9k_rfkill_poll_state`, `ath_start_rfkill_poll`; BTCOEX logic `ath_detect_bt_priority`, timer callbacks `ath_btcoex_period_timer`/`ath_btcoex_no_stomp_timer`, and lifecycle functions `ath9k_start_btcoex`, `ath9k_stop_btcoex`, `ath9k_init_btcoex`.
- Dependencies: `ath9k.h`, LED classdev API, cfg80211 rfkill polling, timer API, power-save wrappers, and hardware BTCOEX/MCI helpers.
- Integration role: driver-side policy code layered over generic ath9k GPIO and BTCOEX hardware primitives.
- Risks: timer callbacks mix power-state checks, GPIO sampling, and coexistence state machines; MCI and legacy coexistence paths diverge substantially.
- Study notes: LED polarity is configurable (`led_active_high`), and rfkill polling is only enabled when hardware advertises `ATH9K_HW_CAP_RFSILENT`.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hif_usb.c`
- Purpose: USB transport implementation for ath9k_htc devices, covering probe, firmware loading, URB lifecycle, TX aggregation, RX stream parsing, suspend/resume, and disconnect.
- Important symbols: USB ID table `ath9k_hif_usb_ids`; TX callbacks/path `hif_usb_send_*`, `__hif_usb_tx`, `hif_usb_tx_cb`; RX callbacks `ath9k_hif_usb_rx_cb`, `ath9k_hif_usb_reg_in_cb`, stream parser `ath9k_hif_usb_rx_stream`; URB alloc/dealloc helpers; firmware flow `ath9k_hif_request_firmware`, `ath9k_hif_usb_download_fw`, `ath9k_hif_usb_firmware_cb`; driver hooks `ath9k_hif_usb_probe`, suspend/resume, disconnect.
- Dependencies: USB core, firmware API, `htc.h`/`hif_usb.h`, skbuff APIs, and ath9k HTC callbacks (`ath9k_htc_rx_msg`, `ath9k_htc_txcompletion_cb`, `ath9k_htc_hw_*`).
- Integration role: concrete `ath9k_htc_hif` transport backend bridging USB endpoints to the higher HTC/WMI stack.
- Risks: many lock/anchor/state interactions; TX uses pooled URBs plus a separate mgmt path, RX has partial-frame reassembly across URBs via `remain_skb`. These are the most failure-prone maintenance areas.
- Study notes: firmware naming falls back across minor versions, and some devices first enumerate as storage and need `send_eject_command()` before real probe.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hif_usb.h`
- Purpose: USB HIF constants, firmware naming rules, endpoint IDs, queue/URB sizing, and transport-private structs.
- Important symbols: firmware path/version macros (`HTC_FW_PATH`, `MAJOR_VERSION_REQ`, `FIRMWARE_MINOR_IDX_*`); endpoint constants `USB_WLAN_TX_PIPE` etc.; transport sizing constants (`MAX_TX_URB_NUM`, `MAX_RX_BUF_SIZE`, `MAX_PKT_NUM_IN_TRANSFER`); structs `tx_buf`, `rx_buf`, `hif_usb_tx`, `cmd_buf`, `hif_device_usb`.
- Dependencies: consumed by `hif_usb.c` and transitively by `htc.h`; uses kernel USB, skbuff, list, spinlock, completion primitives through included headers there.
- Integration role: private ABI between the HTC USB core and the USB transport implementation.
- Risks: transport state is spread across flags, anchors, counters, and partial-RX fields (`remain_skb`, `rx_remain_len`, `rx_transfer_len`, `rx_pad_len`); invariants are implicit.
- Study notes: `IS_AR7010_DEVICE()` treats both `AR9280_USB` and `AR9287_USB` as the AR7010-style firmware family selector.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc.h`
- Purpose: central public header for the ath9k HTC/USB stack: host-target wire structs, driver-private state, queue definitions, debug macros, and subsystem prototypes.
- Important symbols: packed target protocol structs (`tx_frame_hdr`, `ath9k_htc_target_vif`, `ath9k_htc_target_sta`, stats structs); queue/type constants (`ATH9K_HTC_*`); major state holders `ath9k_htc_rx`, `ath9k_htc_tx`, `ath9k_htc_priv`; SKB control accessor `HTC_SKB_CB`.
- Dependencies: Linux USB, firmware, netdevice, mac80211, LEDs, and internal ath9k headers `common.h`, `htc_hst.h`, `hif_usb.h`, `wmi.h`.
- Integration role: shared contract across HTC driver files and between transport, WMI/HTC messaging, TX/RX, beaconing, debugfs, LEDs, power save, and BTCOEX.
- Risks: many packed structs are on-wire ABI and endian-sensitive; changing field order/size is high-risk. Debug-stat macros depend on `drv_priv` existence.
- Study notes: `ath9k_htc_priv` is the key map of subsystem ownership and scheduling objects.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_beacon.c`
- Purpose: HTC-mode beacon scheduling and transmission, including beacon queue setup, SWBA handling, per-slot multi-VIF beaconing, buffered broadcast delivery, and CSA completion.
- Important symbols: `ath9k_htc_beaconq_config`; mode-specific config helpers `*_sta`, `*_ap`, `*_adhoc`; transmit helpers `ath9k_htc_send_buffered`, `ath9k_htc_send_beacon`; slot logic `ath9k_htc_choose_bslot`, `ath9k_htc_assign_bslot`, `ath9k_htc_remove_bslot`, `ath9k_htc_set_tsfadjust`; top-level `ath9k_htc_swba`.
- Dependencies: `htc.h`, mac80211 beacon/buffered-broadcast helpers, WMI interrupt commands, ath common beacon config helpers, HTC TX path.
- Integration role: translates firmware SWBA events and mac80211 beacon state into actual HTC beacon/CAB transmissions for up to `ATH9K_HTC_MAX_BCN_VIF` interfaces.
- Risks: slot-based multi-beacon logic assumes shared beacon interval constraints; CAB send path drops frames if headroom/slots are insufficient. Beacon-stuck detection triggers fatal reset after repeated pending beacons.
- Study notes: `tsfadjust` is precomputed per slot and written into beacon timestamps before transmit.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_debug.c`
- Purpose: ath9k_htc debugfs and ethtool statistics surface.
- Important symbols: debugfs readers for target interrupt/TX/RX stats, host TX/RX accounting (`read_file_xmit`, `read_file_skb_rx`, `read_file_slot`, `read_file_queue`), debug-mask read/write, ethtool string/stat tables, `ath9k_htc_init_debug`, `ath9k_htc_deinit_debug`.
- Dependencies: `htc.h`, debugfs, simple_read helpers, WMI command macros, ath common spectral/debug helpers.
- Integration role: exposes both firmware-reported counters and host-side queue/SKB accounting collected via macros in `htc.h`.
- Risks: the `WMI_CMD(...)` sites rely on macro side effects into local `ret`/response storage, which is non-obvious from this file alone; this code is therefore macro-contract sensitive.
- Study notes: ethtool stats are a compact subset, while debugfs exposes richer transport and PHY error counters.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_gpio.c`
- Purpose: HTC-specific GPIO-adjacent support: 3-wire Bluetooth coexistence workqueues, LED control, and rfkill polling.
- Important symbols: BTCOEX work handlers `ath_btcoex_period_work` and `ath_btcoex_duty_cycle_work`, lifecycle helpers `ath9k_htc_init_btcoex`, `ath9k_htc_start_btcoex`, `ath9k_htc_stop_btcoex`; LED helpers `ath9k_configure_leds`, `ath9k_init_leds`, `ath9k_deinit_leds`, `ath9k_led_work`; rfkill helpers `ath_is_rfkill_set`, `ath9k_htc_rfkill_poll_state`, `ath9k_start_rfkill_poll`.
- Dependencies: `htc.h`, mac80211 workqueue helpers, LED classdev, ath9k GPIO/BTCOEX hardware primitives, cfg80211 rfkill polling.
- Integration role: mirrors some non-HTC GPIO/BTCOEX policy, but adapted to HTC firmware/USB devices and delayed-work scheduling.
- Risks: BTCOEX support is product-string gated (`"wb193"`) and only handles the 3-wire scheme here; LEDs are toggled asynchronously through queued work, so ordering with teardown matters.
- Study notes: LED pin selection differs from non-HTC ath9k, with explicit handling for `AR9287`, `AR9271`, and `7010` devices.
