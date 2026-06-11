## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.c`
- Purpose: main RTL8192DU PHY/baseband/RF control implementation. It owns BB register access, MAC/BB/RF table programming, band/bandwidth/channel switching, IQK/LCK calibration, RF power-state transitions, and PA bias initialization.
- Important symbols/config: large static channel/register parameter tables (`rf_reg_pram_c_5g`, `rf_reg_param_for_c_cut_2g`, `rf_imr_param_normal`, `targetchnl_{2g,5g}`) drive per-band/per-channel RF programming. Exported entry points include `rtl92du_phy_bb_config`, `rtl92du_phy_rf_config`, `rtl92du_phy_set_bw_mode`, `rtl92du_phy_sw_chnl`, `rtl92du_phy_iq_calibrate`, `rtl92du_phy_lc_calibrate`, `rtl92du_phy_set_rf_power_state`, and `rtl92du_update_bbrf_configuration`.
- Dependencies: heavily coupled to rtlwifi core helpers (`rtl_read_*`, `rtl_write_*`, `rtl_set_bbreg`, `rtl_set_rfreg`, debug macros), rtl8192d-common PHY/RF helpers (`rtl92d_*`), USB speed detection, efuse contents, and the table arrays from `table.c`. `rf.c` provides cross-PHY power-up/power-down helpers.
- Integration role: this is the hardware-sequencing layer consumed by HAL ops in `sw.c`; most runtime radio behavior funnels through `rtl92du_phy_sw_chnl()` and the calibration helpers it calls.
- Risks: state is spread across many flags (`during_mac1init_radioa`, `during_mac0init_radiob`, `sw_chnl_inprogress`, `set_bwmode_inprogress`, `lck_inprogress`) with many side effects; incorrect ordering can corrupt the “other” PHY in dual-MAC/dual-PHY mode. The code is table- and magic-value-heavy, has duplicated 2.4/5 GHz calibration logic, and relies on busy waits plus raw register pokes. Several paths are USB-high-speed-only, so behavior differs by bus speed.
- Study notes: trace init as `rtl92du_phy_bb_config()` -> `_rtl92du_phy_bb_config()` and `rtl92du_phy_rf_config()` -> `rtl92du_phy_rf6052_config()`. Trace runtime channel change as `rtl92du_phy_sw_chnl()` -> `_rtl92du_phy_reload_imr_setting()` -> `_rtl92du_phy_switch_rf_setting()` -> `rtl92du_phy_reload_iqk_setting()`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.h`
- Purpose: public PHY/RF interface for the RTL8192DU subdriver.
- Important symbols/config: declares exported BB/RF accessors, init/config hooks, channel/bandwidth switching, power-state control, IQK/LCK entry points, and PA bias setup.
- Dependencies: uses `struct ieee80211_hw`, `enum nl80211_channel_type`, `enum rf_content`, `enum radio_path`, and `enum rf_pwrstate` from included driver/mac80211 headers.
- Integration role: binds `phy.c` into other RTL8192DU units; `sw.c` wires many of these functions into `rtl_hal_ops`.
- Risks: header is thin and purely declarative, so correctness depends on external consumers matching the sequencing expectations in `phy.c`.
- Study notes: useful as the smallest exported surface of the RTL8192DU PHY layer.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.c`
- Purpose: RF-table loading and cross-PHY power gating for RTL8192DU.
- Important symbols/config: `rtl92du_phy_enable_anotherphy()` temporarily powers the sibling PHY so one MAC can program the other PHY’s radio tables; `rtl92du_phy_powerdown_anotherphy()` undoes that; `rtl92du_phy_rf6052_config()` orchestrates radio A/B table loading for single-PHY and dual-MAC/dual-PHY topologies.
- Dependencies: relies on PHY register definitions in `rtlpriv->phy.phyreg_def`, BB/RF register helpers, `phy.h` table-loading entry point `rtl92du_phy_config_rf_with_headerfile()`, and mode/band flags in `rtl_hal`.
- Integration role: this is the RF configuration backend called by `rtl92du_phy_rf_config()` in `phy.c`.
- Risks: the logic rewrites `rfpath` mid-loop and reuses path A to load `radiob_txt` in some dual-PHY cases; that is hard to reason about and easy to break. It also toggles `during_mac*init_*` flags as global side channels, so reentrancy would be dangerous.
- Study notes: follow the three topology cases in `rtl92du_phy_rf6052_config()` first: normal single-PHY, MAC0-on-2G dual-PHY bootstrap, and MAC1-on-5G dual-PHY bootstrap.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.h`
- Purpose: RF-side public interface for RTL8192DU.
- Important symbols/config: exposes the RF6052 configurator and the sibling-PHY power helpers.
- Dependencies: only `struct ieee80211_hw` and `bool`.
- Integration role: lets `phy.c` call into `rf.c` without depending on its internals.
- Risks: minimal; the real risk is that these helpers manipulate shared hardware state outside their own file.
- Study notes: read alongside `rf.c`; the three prototypes map directly to that file’s only exported behaviors.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/sw.c`
- Purpose: RTL8192DU software/driver glue. It initializes per-device state, shares cross-interface resources for dual-interface USB devices, defines HAL ops/config, registers USB IDs, and requests firmware asynchronously.
- Important symbols/config: `rtl92du_init_shared_data()` allocates or shares `curveindex_{2g,5g}` and two mutexes between the two USB interfaces; `rtl92du_init_sw_vars()` seeds DM/PSC defaults, allocates `pfirmware`, and requests `rtlwifi/rtl8192dufw.bin`. `rtl8192du_hal_ops`, `rtl92du_mod_params`, `rtl92du_interface_cfg`, and `rtl92du_hal_cfg` define the driver’s integration contract.
- Dependencies: USB core, rtlwifi common framework, many rtl8192d-common helpers, and local PHY/DM/HW/TRX/LED modules.
- Integration role: central registration point for the RTL8192DU driver; this is where PHY/TRX functions become active through `rtl_hal_ops`.
- Risks: shared-data ownership is subtle because both interfaces may point to the same allocations and mutexes; cleanup depends on detecting whether the peer interface still exists. Firmware loading is async, so code must tolerate partially initialized state until the callback runs.
- Study notes: start with `rtl92du_init_sw_vars()` and `rtl8192du_hal_ops`; they show which local functions matter at runtime. Then inspect the shared-data init/deinit pair to understand dual-interface lifetime.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.c`
- Purpose: compiled-in hardware initialization tables for RTL8192DU MAC/BB/RF/AGC programming.
- Important symbols/config: arrays such as `rtl8192du_phy_reg_2tarray`, `rtl8192du_phy_reg_array_pg`, `rtl8192du_radio{a,b}_2tarray`, internal-PA variants, `rtl8192du_mac_2tarray`, and AGC tables for generic/2G/5G modes.
- Dependencies: consumed by `phy.c` and `rf.c`; lengths are declared in `table.h`.
- Integration role: replaces external text/header blobs with static C data so init code can replay register/value pairs directly.
- Risks: almost entirely opaque magic constants. Any mismatch between array contents, declared lengths, or replay logic in `phy.c`/`rf.c` will fail at runtime with little local validation.
- Study notes: treat this as data, not control flow. The useful mapping is which array each init path chooses in `phy.c` and `rf.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.h`
- Purpose: table length constants and extern declarations for the RTL8192DU init data arrays.
- Important symbols/config: defines array sizes like `PHY_REG_2T_ARRAYLENGTH`, `RADIOA_2T_ARRAYLENGTH`, `AGCTAB_*_ARRAYLENGTH`, then exposes all arrays from `table.c`.
- Dependencies: included by `phy.c` and `rf.c`.
- Integration role: compile-time contract between the data tables and the replay loops.
- Risks: if lengths drift from `table.c`, consumers will walk malformed data with no local protection.
- Study notes: use this file to quickly identify the table families and their intended cardinality.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.c`
- Purpose: RTL8192DU transmit descriptor construction and USB endpoint/queue mapping.
- Important symbols/config: `rtl92du_tx_fill_desc()` populates the hardware TX descriptor, handling rate selection, short GI, AMPDU, RTS/CTS, BW/subcarrier settings, encryption type, QoS/RDG, MACID/rate-id, and descriptor checksum. Endpoint logic is split across `_rtl92du_config_out_ep()`, mapping helpers, `rtl92du_endpoint_mapping()`, and `rtl92du_mq_to_hwq()`.
- Dependencies: rtlwifi TX helper macros, mac80211 TX metadata, USB endpoint state in `struct rtl_usb`, and queue/rate constants from common headers plus local `trx.h`.
- Integration role: HAL TX path backend named in `rtl8192du_hal_ops` and USB interface config in `sw.c`.
- Risks: `rtl92du_tx_cleanup()` and `rtl92du_tx_post_hdl()` are effectively no-ops, so any required post-submit cleanup or completion policy must live elsewhere. Descriptor setup is sensitive to band-specific rate floors and aggregation state; mistakes here are packet-format bugs, not just policy issues.
- Study notes: read `rtl92du_tx_fill_desc()` together with the inline bit setters in `trx.h`; then read endpoint mapping bottom-up from `_rtl92du_config_out_ep()` to `rtl92du_endpoint_mapping()`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.h`
- Purpose: RTL8192DU TX-path constants, a few descriptor bit setters, and TRX function declarations.
- Important symbols/config: queue-select bitmasks (`TX_SELE_*`), page-allocation constants for normal/WMM/dual-MAC layouts, and inline setters for `bmc`, `agg_break`, and descriptor checksum fields.
- Dependencies: uses kernel bit helpers and `__le32`.
- Integration role: small local companion to `trx.c`; keeps RTL8192DU-specific TX descriptor quirks near the TX implementation.
- Risks: only a tiny subset of descriptor fields are defined locally, so most TX format knowledge is dispersed across common headers and this file.
- Study notes: the page-count constants are configuration data for higher-level TX queue setup; the inline setters show which descriptor fields this driver customizes locally.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/Makefile`
- Purpose: Kbuild object list for the RTL8192EE driver.
- Important symbols/config: `rtl8192ee-objs` enumerates the module’s constituent objects; `obj-$(CONFIG_RTL8192EE) += rtl8192ee.o` ties build inclusion to the kernel config option.
- Dependencies: standard kernel Kbuild.
- Integration role: build-time aggregation only.
- Risks: low; ordering mistakes can still matter when object-local init assumptions exist, but nothing dynamic is visible here.
- Study notes: quickest file for establishing the RTL8192EE module surface.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/def.h`
- Purpose: RTL8192EE local definitions for descriptor rates, queue selectors, RX descriptor count, and chip versions.
- Important symbols/config: `enum version_8192e`, `enum rtl_desc_qsel`, and `enum rtl_desc92c_rate`; helper macros `IS_HT_RATE`, `IS_CCK_RATE`, `IS_OFDM_RATE`; channel-offset constants.
- Dependencies: shared by multiple RTL8192EE source files.
- Integration role: common semantic constants for TX/RX/DM/FW code.
- Risks: rate enum is named `92c` even in a `92e` file, which signals reuse across chips and can hide subtle hardware mismatches if assumptions diverge.
- Study notes: this is the minimum glossary for interpreting TX rates and queue IDs in the RTL8192EE sources.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/dm.c`
- Purpose: RTL8192EE dynamic-management logic: false-alarm accounting, DIG, CCK CCA thresholding, RSSI monitoring, EDCA turbo, rate adaptation mask refresh, primary CCA handling, adaptivity/EDCCA, ATC/crystal tracking, and the watchdog loop that runs them.
- Important symbols/config: key routines are `rtl92ee_dm_false_alarm_counter_statistics()`, `rtl92ee_dm_dig()`, `rtl92ee_dm_check_rssi_monitor()`, `rtl92ee_dm_check_edca_turbo()`, `rtl92ee_dm_dynamic_primary_cca_check()`, `rtl92ee_dm_dynamic_atc_switch()`, `rtl92ee_dm_init()`, and `rtl92ee_dm_watchdog()`.
- Dependencies: BB/MAC register helpers, `dm.h` thresholds/register names, firmware H2C helper `rtl92ee_fill_h2c_cmd()`, entry-list iteration, and generic rate-table update hooks from `cfg->ops`.
- Integration role: policy layer that continuously retunes radio behavior after initialization; `rtl92ee_dm_watchdog()` is the periodic entry point.
- Risks: behavior is heuristic-heavy and threshold-driven, with many magic cutoffs. Several functions keep `static` local state (`last_txok_cnt`, `last_rxok_cnt`, `count_down`), which is shared across all devices using this module, not per-device. That is a real multi-device coupling risk.
- Study notes: the watchdog path is the best map: gather counters -> RSSI -> DIG/adaptivity/CCA -> rate mask -> EDCA -> ATC -> primary CCA. Read `dm.h` alongside this file for threshold meaning.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/dm.h`
- Purpose: constant/configuration header for RTL8192EE dynamic management.
- Important symbols/config: threshold values (`OFDMCCA_TH`, `DM_DIG_FA_TH*`, `CFO_THRESHOLD_*`), state enums encoded as macros (`MF_*`, `DM_RATR_STA_*`, ATC status), and a large register map grouped by RF/BB/MAC pages.
- Dependencies: consumed throughout `dm.c` and likely other RTL8192EE modules.
- Integration role: centralizes the hardware register addresses and heuristic tunables that drive DM behavior.
- Risks: dense macro namespace and many hard-coded thresholds mean changes have broad behavioral effects. Register naming is accurate but verbose; misuse is easy because many addresses are near each other and page-based.
- Study notes: use this file as the lookup table when reading `dm.c`; nearly every “why this register?” question resolves here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.c`
- Purpose: RTL8192EE firmware transport and firmware-command logic. It downloads firmware, serializes H2C commands, manages reserved-page packet templates, and sends power/P2P/media-status commands.
- Important symbols/config: `_rtl92ee_enable_fw_download()`, `_rtl92ee_write_fw()`, `_rtl92ee_fw_free_to_go()`, `rtl92ee_download_fw()`, `_rtl92ee_fill_h2c_command()`, `rtl92ee_fill_h2c_cmd()`, `rtl92ee_firmware_selfreset()`, `rtl92ee_set_fw_pwrmode_cmd()`, `rtl92ee_set_fw_rsvdpagepkt()`, `rtl92ee_set_p2p_ps_offload_cmd()`, `rtl92ee_c2h_ra_report_handler()`. `reserved_page_packet` is a static 1 KiB frame template block patched with current MAC/BSSID.
- Dependencies: rtlwifi firmware helpers (`rtl_fw_page_write`, `rtl_fill_dummy`, `rtl_cmd_send_packet`), power-save and BT-coexistence state, H2C command encodings from `fw.h`, and numerous register definitions.
- Integration role: glue between host driver state and MCU firmware behavior; the rest of the driver uses this file to offload power save, reserved management frames, and rate-report handling.
- Risks: intense reliance on polling, magic register values, and firmware mailbox state. `_rtl92ee_fill_h2c_command()` busy-waits on a global `h2c_setinprogress` flag and hardware mailbox readiness. `reserved_page_packet` is mutable global data, so concurrent use would need careful serialization.
- Study notes: separate it into three concerns while reading: download path, H2C transport path, and feature-specific command builders.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.h`
- Purpose: firmware protocol definitions for RTL8192EE.
- Important symbols/config: firmware size/page constants, H2C command lengths and IDs, RPWM/firmware power-state bits, `enum rtl8192e_h2c_cmd`, and macros for encoding power-mode, reserved-page, and media-status H2C payloads.
- Dependencies: used by `fw.c` and any caller building firmware commands.
- Integration role: ABI surface between host code and RTL8192EE firmware.
- Risks: there are visible maintainability hazards here. `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice. `H2C_92E_P2P_PS_OFFLOAD = 024` is an octal literal, which is legal C but easy to misread. `SET_H2CCMD_MSRRPT_PARM_MACID` and `_MACID_END` use `__ph2ccmd` instead of `__cmd`, which looks like a latent macro typo.
- Study notes: this file is best read as a protocol header, not driver logic. Pair each macro family with the corresponding builder in `fw.c`.
