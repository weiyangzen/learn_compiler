## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/wifi.h`
- Purpose: central shared header for the older `rtlwifi` driver stack, defining common constants, enums, state structs, ops tables, and inline register/helpers used across PCI/USB Realtek chip implementations.
- Important symbols: `struct rtl_priv` is the top-level per-device container; `struct rtl_hal_ops` and `struct rtl_intf_ops` are the main hardware/interface vtables; `struct rtl_hal_cfg` binds chip config, ops, module params, and register maps; `struct rtl_mac`, `rtl_phy`, `rtl_dm`, `rtl_efuse`, `rtl_ps_ctl`, `rtl_security` partition major runtime state.
- Hardware/config vocabulary is encoded here: `enum hardware_type`, `enum hw_variables`, `enum rtl_var_map`, `enum rtl_desc_rate`, RF/channel/band enums, WoWLAN reasons, power-save flags, beamforming/aggregation constants, EEPROM/tx-power table sizes.
- Dependencies: Linux core/mac80211 types (`struct ieee80211_hw`, `sta`, `vif`, `sk_buff`), USB/device APIs, bit helpers, and local `debug.h`. Many structs are ABI-like contracts between common code and chip-specific files.
- Integration role: this header is the contract layer between generic rtlwifi logic and per-chip HAL implementations. Inline helpers like `rtl_read_*`, `rtl_write_*`, `rtl_get_bbreg`, `rtl_set_rfreg`, `rtl_tx_skb_cb_info`, `rtl_find_sta` standardize access and assume ops/config tables are populated correctly.
- Risks: duplicated macro blocks near the top (`MASKBYTE*`, `MASKDWORD`, etc.) make drift easy; many large fixed-size arrays couple code to compile-time limits; packed structs/bitfields (`rtl_sta_info`, `aci_aifsn`, `p2p_ps_offload_t`) are layout-sensitive; `rtl_tx_skb_cb_info()` relies on `mac80211` driver-data storage size; numerous enum numeric values are externally meaningful for firmware/register programming.
- Study notes: read this as a schema file, not behavior. To understand any feature, trace from `rtl_priv` sub-struct to the matching `rtl_hal_ops` callback, then to the chipset file that fills that callback table.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/Kconfig`
- Purpose: Kconfig entry point for the newer `rtw88` driver family, exposing the top-level menu, internal component symbols, chipset symbols, bus frontends, and optional debug/LED support.
- Important configuration structure: `RTW88` is the user-visible umbrella; `RTW88_CORE`, `RTW88_PCI`, `RTW88_SDIO`, `RTW88_USB` are internal building blocks; chip-family symbols (`RTW88_8822B`, `RTW88_8723X`, `RTW88_88XXA`, etc.) are selected by concrete device modules like `RTW88_8822BE` or `RTW88_8812AU`.
- Dependencies: bus modules depend on `PCI`, `MMC`, or `USB`; `RTW88_CORE` selects `WANT_DEV_COREDUMP`; `RTW88_LEDS` depends on `LEDS_CLASS=y || LEDS_CLASS=MAC80211` and defaults on.
- Integration role: this file controls which objects the Makefile will build and expresses the intended layering: shared core, shared bus code, shared chip-family code, then concrete device modules.
- Risks: most family symbols are hidden `tristate`s, so selection correctness depends on the concrete module entries; a miswired `select` would silently omit needed code. `RTW88_DEBUGFS` only depends on `RTW88_CORE` in this file, so any stronger debugfs gating must exist elsewhere.
- Study notes: map each user-visible device option to its `select` chain, then compare with the Makefile target names to understand the final module composition.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/Makefile`
- Purpose: maps Kconfig symbols to the actual `rtw88` object graph built by kbuild.
- Important composition: `rtw88_core.o` is assembled from shared logic (`main.o`, `mac80211.o`, `tx.o`, `rx.o`, `mac.o`, `phy.o`, `coex.o`, `fw.o`, `ps.o`, `sec.o`, `bf.o`, `sar.o`, `regd.o`), with `wow.o` behind `CONFIG_PM` and `led.o` behind `CONFIG_RTW88_LEDS`.
- Chip-family layering is explicit: common family libraries like `rtw88_8822b.o`, `rtw88_8723x.o`, `rtw88_88xxa.o` are separate from concrete transport/device wrappers like `rtw88_8822be.o`, `rtw88_8723du.o`, `rtw88_8812au.o`.
- Bus abstractions are also standalone modules: `rtw88_pci.o`, `rtw88_sdio.o`, `rtw88_usb.o`.
- Integration role: this is the mechanical realization of the Kconfig hierarchy. It shows which source files are shared broadly versus which are chip- or bus-specific.
- Risks: naming consistency matters because symbol/module names are tightly coupled to Kconfig. Missing an object here would produce link-time or runtime feature gaps even if Kconfig symbols exist.
- Study notes: for any feature path, identify whether it lives in core, family, device wrapper, or bus module first; that usually predicts where register programming versus transport glue resides.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/bf.c`
- Purpose: implements `rtw88` beamforming control, especially beamformee setup/teardown, MU/SU sounding configuration, CSI rate tuning, and MU group table programming.
- Important functions: `rtw_bf_assoc()` and `rtw_bf_disassoc()` manage per-vif beamformee role assignment and bookkeeping; `rtw_bf_enable_bfee_su()`/`rtw_bf_enable_bfee_mu()` program hardware registers for SU/MU beamformee mode; `rtw_bf_remove_bfee_*()` tears those settings down; `rtw_bf_phy_init()` initializes beamforming-related MAC/BB defaults; `rtw_bf_cfg_csi_rate()` adapts CSI report rate from RSSI.
- Dependencies: relies on `struct rtw_dev`, `struct rtw_vif`, `struct rtw_bfee`, chip limits from `rtwdev->chip`, mac80211 station/VHT capability state, and register helpers/macros from `reg.h`/`bf.h`. Actual chip-specific enablement is delegated via `rtw_chip_config_bfee()`.
- Integration role: sits between mac80211 association state and low-level beamforming hardware programming. It selects role/capability, updates shared `bf_info`, then either programs generic registers directly or dispatches chip hooks.
- Risks: `rtw_bf_assoc()` drops the RCU read lock before consuming `sta`/`vht_cap`, so the pointer lifetime is only safe if the surrounding mac80211 assumptions hold; `fixrate_en` is ignored in `rtw_bf_cfg_csi_rate()`; the low-RSSI branch appears to write `DESC_RATE54M` into the CSI rate field while returning `DESC_RATE24M`, which is worth verifying against hardware intent.
- Study notes: the role split is key. MU handling uses `REG_ASSOCIATED_BFMER0_INFO` plus GID/user-position tables, while SU uses one of two SU register slots tracked by `bfer_su_reg_maping`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/bf.h`
- Purpose: beamforming-specific register map, bit definitions, small parameter structs, and helper wrappers for chip beamforming callbacks.
- Important symbols: register addresses like `REG_TXBF_CTRL`, `REG_ASSOCIATED_BFMER0_INFO`, `REG_MU_TX_CTL`, `REG_WMAC_MU_BF_CTL`; bit masks such as `BIT_MASK_BEAMFORM`, `BIT_MASK_CSI_RATE`, `BIT_MASK_R_MU_TABLE_VALID`; parameter structs `cfg_mumimo_para` and `mu_bfer_init_para`.
- Dependencies: depends on `struct rtw_dev`, `rtw_vif`, `rtw_bfee`, mac80211 types, and chip ops supplied elsewhere. Inline wrappers call optional chip methods `config_bfee`, `set_gid_table`, and `cfg_csi_rate`.
- Integration role: provides the shared ABI for `bf.c` and chip backends. The inline wrappers are the extension points where chip code can override or augment generic behavior.
- Risks: register constants and bit encodings are hardware-facing and brittle; helper wrappers silently no-op when chip ops are missing, so unsupported hardware can fail by omission rather than explicit error.
- Study notes: read this file together with `bf.c`; the header defines the programming surface, while `bf.c` shows the actual sequencing.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/coex.c`
- Purpose: implements the Bluetooth/Wi-Fi coexistence state machine for `rtw88`, including scoreboard handling, TDMA/table selection, antenna-path switching, RF parameter tuning, BT mailbox queries, and debugfs reporting.
- Important structure of the code: `rtw_coex_run_coex()` is the main decision engine. It updates Wi-Fi state, checks BT state, then selects an action path such as `rtw_coex_action_wl_under5g()`, `rtw_coex_action_bt_idle()`, `rtw_coex_action_bt_a2dp_hid()`, `rtw_coex_action_freerun()`, etc. Actions ultimately program coexistence tables, TDMA patterns, antenna routing, and power/gain settings.
- State inputs: Wi-Fi flags (`RTW_FLAG_SCANNING`, `RTW_FLAG_BUSY_TRAFFIC`, power-state flags), throughput stats, RSSI states, channel/bandwidth, BT info C2H payloads, HID metadata, scoreboard bits, efuse antenna-sharing config, and chip capability tables.
- Dependencies: heavy use of chip descriptors (`rtw_chip_info` tables for shared/non-shared antenna table/TDMA/RF profiles), firmware control helpers (`rtw_fw_*`), register IO helpers, LPS/IPS control, delayed work, and optional LTE coexistence indirect registers.
- Integration role: this file is the policy layer for coexistence. Chip-specific ops provide tables and per-chip control hooks, firmware provides BT-side communication, and `coex.c` arbitrates the runtime mode transitions based on live traffic/link state.
- Risks: behavior depends on many magic table indices and undocumented register values, so regressions can be hard to reason about; many decisions hinge on counters and delayed-work timing; request/response paths like `rtw_coex_info_request()` assume mailbox response arrival within `10ms`; several local placeholders are visibly unfinished or fixed (`ant_distance = 10`, `rf4ce_en = false`, `ap_enable = false`, `num_of_active_port = 1`), so some branches are effectively stubbed.
- Debugfs block: `rtw_coex_display_coex_info()` exposes a large observability surface, including derived coexistence mode, scoreboard, TDMA/table cases, BT firmware/version data, traffic counters, PHY error counters, and per-vif/per-sta stats.
- Study notes: first understand the coarse mode split: 5 GHz shortcut, BT-disabled handling, LPS/IPS handling, then profile-driven 2.4 GHz algorithms. After that, map a chosen action to `rtw_coex_table()`, `rtw_coex_tdma()`, and `rtw_coex_set_ant_path()`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/coex.h`
- Purpose: coexistence public header defining enums, thresholds, request opcodes, scoreboard bits, TDMA/table control vocabulary, small parameter structs, and exported APIs used by the rest of `rtw88`.
- Important symbols: run reasons (`enum coex_runreason`), antenna phases, BT status/profile/algorithm enums, scoreboard bits (`COEX_SCBD_*`), RSSI-state helpers, notification enums for IPS/LPS/scan/connect/media events, and small structs like `coex_table_para`, `coex_tdma_para`, `coex_rf_para`, `coex_5g_afh_map`.
- Dependencies: chip-specific coexistence hooks are abstracted through inline wrappers like `rtw_coex_set_init()`, `rtw_coex_set_ant_switch()`, `rtw_coex_set_gnt_fix()`, `rtw_coex_set_wl_tx_power()`, and `rtw_coex_set_wl_rx_gain()`, all dispatched through `rtw_chip_info->ops`.
- Integration role: this header is the stable interface for coexistence notifications and chip hooks. Other subsystems call `rtw_coex_*_notify()` entry points; chip code implements the lower-level setup callbacks.
- Risks: many enums and bit positions are protocol/register contract values, so renumbering would break behavior; the response parsing macros cast payloads to `__le64 *`, so callers must provide sufficiently aligned and sized buffers.
- Study notes: the header gives the vocabulary needed to read `coex.c`. In particular, scoreboard semantics, TDMA phase names, and reason codes explain most of the control flow there.
