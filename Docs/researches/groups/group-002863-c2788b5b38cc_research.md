## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.c`
- Purpose: runtime “dynamic mechanism” logic for RTL8188EE: DIG/initial gain control, false-alarm accounting, CCK packet-detect thresholding, dynamic TX power, thermal-based TX power tracking, EDCA turbo, rate-mask refresh, RSSI/PWDB monitoring, and antenna diversity/training.
- Important symbols/configuration: `ofdmswing_table`, `cck_tbl_ch1_13`, `cck_tbl_ch14`, `CAL_SWING_OFF`, `rtl88e_set_iqk_matrix()`, `rtl88e_dm_dig()`, `dm_txpower_track_cb_therm()`, `rtl88e_dm_watchdog()`. State lives mostly in `rtlpriv->dm`, `rtlpriv->dm_digtable`, `rtlpriv->falsealm_cnt`, `rtlpriv->phy`, and antenna state in `fat_table`.
- Dependencies: extensive BB/RF register access through `rtl_set_bbreg`, `rtl_get_bbreg`, `rtl_set_rfreg`, `rtl_write_byte/dword`; calibration and TX power helpers from `phy.c`; station lookup/rate table update through core ops; timer callback integration for fast antenna training.
- Integration role: this file is the periodic adaptation engine. `rtl88e_dm_init()` seeds DM state during hardware init, and `rtl88e_dm_watchdog()` is the regular control loop gated on RF/firmware power state.
- Risks: many hard-coded thresholds/register addresses; several static counters make behavior stateful across invocations. There are visible bug risks: `rtl88e_dm_txpower_track_adjust()` computes `ofdm_base - ofdm_val` even in the “increase” branch, which can underflow in `u8`; `dm_txpower_track_cb_therm()` bounds `ofdm_index` using `rtldm->ofdm_index[i] < ofdm_min_index` instead of the newly computed `ofdm_index[i]`; `rtl88e_dm_pwdb_monitor()` updates `last_record_*` with deltas rather than totals, which makes later delta calculations suspect.
- Study notes: read this as a collection of independent feedback loops tied together by `rtl88e_dm_watchdog()`. The most important flows are false-alarm stats -> DIG/CCK threshold, thermal meter -> TX swing recalibration/IQK/LCK, and per-peer RSSI stats -> antenna choice / rate adaptation.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.h`
- Purpose: register map, thresholds, enums, and external DM entry points for the RTL8188EE dynamic-mechanism subsystem.
- Important symbols/configuration: antenna constants (`MAIN_ANT`, `AUX_ANT`, `*_CG_TRX`, `*_CGCS_RX`), BB/MAC/RF register definitions, DIG thresholds (`DM_DIG_FA_*`), TX power levels (`TXHIGHPWRLEVEL_*`), antenna-diversity enums, and `enum pwr_track_control_method`.
- Dependencies: shared with `dm.c`, `hw.c`, and `phy.c`; register constants are consumed directly by BB/RF programming paths.
- Integration role: serves as the local ABI for DM helpers (`rtl88e_dm_init`, `rtl88e_dm_watchdog`, TX power tracking, antenna callbacks) and centralizes chip-specific tuning constants.
- Risks: dense magic-number header with minimal semantic grouping; duplicated “length” vs “size” table constants invite drift; guard/name comments still reference other chips (`RTL92CE`), so copy/paste heritage is obvious.
- Study notes: use this header as the lookup table when reading `dm.c`; most “why this constant?” questions point back to the threshold macros here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.c`
- Purpose: firmware lifecycle and host-to-controller command path: firmware download, firmware readiness polling, H2C mailbox writes, power-mode/join/AP-offload commands, reserved-page packet download, and P2P PS offload programming.
- Important symbols/configuration: `_rtl88e_enable_fw_download()`, `_rtl88e_write_fw()`, `_rtl88e_fw_free_to_go()`, `_rtl88e_fill_h2c_command()`, `rtl88e_fill_h2c_cmd()`, `rtl88e_set_fw_pwrmode_cmd()`, `rtl88e_set_fw_rsvdpagepkt()`, `rtl88e_set_p2p_ps_offload_cmd()`, and the large static `reserved_page_packet`.
- Dependencies: low-level MAC register access (`REG_MCUFWDL`, HMEBOX regs, TSF, P2P regs), firmware metadata from `rtl_hal`, packet send path via `rtl_cmd_send_packet`, and H2C bitfield helpers/macros from `fw.h`.
- Integration role: bridges driver policy in `hw.c`/power management with the on-chip 8051 firmware. `rtl88ee_hw_init()` depends on `rtl88e_download_fw()`, and many `HW_VAR_*` cases in `hw.c` delegate to H2C senders here.
- Risks: visible error-handling weaknesses. `rtl88e_download_fw()` ignores `buse_wake_on_wlan_fw` and returns `0` even if `_rtl88e_fw_free_to_go()` failed; `_rtl88e_write_fw()` accepts `version` but does not use it; `rtl88e_set_fw_rsvdpagepkt()` ignores `b_dl_finished`. H2C write path busy-waits with spinlock choreography and fixed retry counts, so timing bugs are easy to hide.
- Study notes: the main model is “write firmware image into paged download RAM, poll ready bits, then use H2C mailboxes for runtime commands.” Reserved-page handling is important because firmware power-save features depend on preloaded management frames.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.h`
- Purpose: firmware/H2C constants, power-state bit definitions, H2C command IDs, and helper setters for building firmware command payloads.
- Important symbols/configuration: firmware size/layout constants, `IS_FW_HEADER_EXIST`, H2C payload lengths, firmware PS state bit macros (`FW_PS_*`), `enum rtl8188e_h2c_cmd`, `pagenum_128()`, and inline setters for H2C power-mode fields.
- Dependencies: consumed directly by `fw.c` and by `hw.c` when setting H2C-related `HW_VAR_*`.
- Integration role: this is the protocol definition layer between driver code and RTL8188EE firmware.
- Risks: there are visible maintainability issues. `FW_PWR_STATE_ACTIVE` / `FW_PWR_STATE_RF_OFF` are defined twice; `H2C_88E_P2P_PS_OFFLOAD = 024` is an octal literal in a mostly-hex enum and is easy to misread; include guard still says `RTL92C`.
- Study notes: read this header first when decoding any H2C buffer in `fw.c`; most payload layouts are “write raw bytes into a 1- to 5-byte array, then send.”

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.c`
- Purpose: top-level hardware bring-up and control plane for the PCIe RTL8188EE: MAC init, EEPROM/efuse parsing, firmware-assisted power management, register get/set dispatch, rate-table programming, beacon handling, interrupt control, security CAM setup, RF on/off, and Bluetooth coexist bootstrap.
- Important symbols/configuration: `_rtl88ee_init_mac()`, `rtl88ee_hw_init()`, `rtl88ee_set_hw_reg()`, `rtl88ee_get_hw_reg()`, `_rtl88ee_llt_table_init()`, `_rtl88ee_set_media_status()`, `rtl88ee_update_hal_rate_tbl()`, `_rtl88ee_read_adapter_info()`, `rtl88ee_set_key()`, and BT init helpers.
- Dependencies: almost every subsystem is touched here: `phy.c`, `fw.c`, `dm.c`, CAM/security, efuse, power-sequence parser, PCI rings/descriptors, LED ops, and cfg/intf ops supplied by the broader rtlwifi stack.
- Integration role: this is the chip-specific implementation behind the generic rtlwifi hooks. It orchestrates init order: power sequence -> MAC -> firmware -> PHY/BB/RF -> security -> calibration -> DM.
- Risks: very large switch-based control surface with many magic register writes. Visible suspicious spots include `HW_VAR_ACK_PREAMBLE` using `reg_tmp |= 0xFD` in the “false” branch instead of a clear-mask style operation, `_rtl88ee_set_fw_clock_on()` setting `fw_clk_change_in_progress` to `false` when entering the critical section, and `_rtl88ee_read_adapter_info()` overwriting nonzero `crystalcap` with hardcoded `0x20`.
- Study notes: for orientation, split the file into five domains: power/firmware clocking, generic HW_VAR dispatch, init/EEPROM, rate/security, and BT coexist. `rtl88ee_hw_init()` is the best single entry point to understand subsystem ordering.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.h`
- Purpose: public prototypes for the RTL8188EE hardware-control implementation.
- Important symbols/configuration: entry points for init/shutdown, interrupt handling, network type/QoS, beacon setup, register accessors, rate-table updates, security key programming, BT coexist hooks, and firmware clock-off timer callback.
- Dependencies: included by chip registration/glue code outside this subset and by other local modules.
- Integration role: defines the chip-specific surface exported from `hw.c` to the rest of rtlwifi.
- Risks: header naming is stale (`RTL92CE_HW_H__`), which signals copy-forward maintenance and can make grep-based navigation noisier.
- Study notes: small but useful as an index of the hardware responsibilities implemented in `hw.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/led.c`
- Purpose: software LED control for RTL8188EE, mapping abstract LED actions to MAC LED configuration registers.
- Important symbols/configuration: `rtl88ee_sw_led_on()`, `rtl88ee_sw_led_off()`, `_rtl88ee_sw_led_control()`, `rtl88ee_led_control()`, and use of `REG_LEDCFG1`, `REG_LEDCFG2`, `REG_MAC_PINMUX_CFG`.
- Dependencies: `rtl_priv` state for `led_opendrain`, `rtl_ps_ctl` to suppress some LED actions while RF is off, and LED action enums from the wider rtlwifi core.
- Integration role: hardware-specific LED backend called from `hw.c` and generic link/power events.
- Risks: entirely register-bit driven with little abstraction; only a subset of `ledaction` values is handled explicitly, so many states collapse to “on” or no-op. Open-drain handling changes pinmux state and is easy to break.
- Study notes: behavior is intentionally simple: link/power-on/no-link map to LED on, power-off maps to off, and RF-off policy filters some actions before they reach the pin logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/led.h`
- Purpose: LED control prototypes for the RTL8188EE implementation.
- Important symbols/configuration: declarations for `rtl88ee_sw_led_on`, `rtl88ee_sw_led_off`, and `rtl88ee_led_control`.
- Dependencies: used by `hw.c` and chip glue.
- Integration role: tiny interface header for the LED backend.
- Risks: header guard name is inherited from another chip family (`RTL92CE`), but functional risk is low.
- Study notes: no logic here; use it only to discover the callable LED entry points.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.c`
- Purpose: PHY/BB/RF control and calibration core: BB/RF register accessors, MAC/BB/RF table programming from compiled arrays, TX power index derivation, bandwidth and channel switching, scan-time IO pausing, IQK/LCK calibration, RF path switch, and RF power state transitions.
- Important symbols/configuration: register accessors (`rtl88e_phy_query_*`, `rtl88e_phy_set_*`), table loaders (`phy_config_bb_with_headerfile`, `rtl88e_phy_config_rf_with_headerfile`), channel/bandwidth flow (`rtl88e_phy_set_bw_mode*`, `rtl88e_phy_sw_chnl*`), calibration stack (`rtl88e_phy_iq_calibrate`, `rtl88e_phy_lc_calibrate`, many `_rtl88e_phy_*iqk*` helpers), and RF power control (`rtl88e_phy_set_rf_power_state`).
- Dependencies: heavy dependence on generated tables/macros from `table.h`, RF definitions from `rf.h`, DM state from `dm.h`, EFUSE TX power data, and power-management state from `ps.h`/`rtl_ps_ctl`.
- Integration role: this is the low-level programming layer that `hw.c` and `dm.c` rely on for all radio/baseband state changes. Init, scan, channel change, thermal tracking, and recovery all pass through here.
- Risks: highly stateful, magic-number-heavy calibration code. `RT_CANNOT_IO(hw)` is defined as `false` in `phy.h`, so many “cannot I/O” guards are effectively disabled in this subset. `rtl88e_phy_set_bw_mode()` ignores its `ch_type` parameter and uses `rtlphy->current_chan_bw`; RF configuration is largely path-A specific because the chip is treated as `RF_1T1R` in this code path.
- Study notes: read in layers. First: BB/RF read/write primitives. Second: init-table loaders. Third: operational controls (TX power, bandwidth, channel). Last: IQK/LCK calibration, which is the densest and most hardware-specific part.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.h`
- Purpose: PHY constants, small helper structs/enums, and the exported API for `phy.c`.
- Important symbols/configuration: channel-switch command limits, IQK/LCK constants, TX power/EFUSE layout constants, `enum swchnlcmd_id`, `struct swchnlcmd`, `enum baseband_config_type`, antenna enums, `_ANT_DIV_TYPE`, and all public PHY function prototypes.
- Dependencies: shared by `phy.c`, `dm.c`, and `hw.c`; some constants mirror EEPROM/EFUSE layout and generated table expectations.
- Integration role: local ABI and constant catalog for PHY/radio control.
- Risks: duplicated `IQK_ADDA_REG_NUM` definition, `RT_CANNOT_IO(hw)` hardwired to `false`, several stale guard/name references to older chip families, and multiple typo-prone offset names.
- Study notes: use this header to decode the command mini-DSL used by channel switching and to understand the calibration-related array sizes in `phy.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/pwrseq.c`
- Purpose: concrete power-sequence tables for RTL8188EE, assembled from macro fragments into `struct wlan_pwr_cfg` arrays.
- Important symbols/configuration: `rtl8188ee_power_on_flow`, `rtl8188ee_radio_off_flow`, `rtl8188ee_card_disable_flow`, `rtl8188ee_card_enable_flow`, `rtl8188ee_suspend_flow`, `rtl8188ee_resume_flow`, `rtl8188ee_hwpdn_flow`, `rtl8188ee_enter_lps_flow`, `rtl8188ee_leave_lps_flow`.
- Dependencies: `struct wlan_pwr_cfg` and parser semantics come from `pwrseqcmd.h`; these arrays are consumed by `rtl_hal_pwrseqcmdparsing()` in `hw.c`.
- Integration role: data-only implementation of the chip’s power-state state machine.
- Risks: no executable logic here, so correctness depends entirely on the macro definitions in `pwrseq.h`; any mismatch between step counts and macro expansions would be silent at compile time unless array sizes catch it.
- Study notes: this file is best read together with `pwrseq.h`; by itself it just binds names to flows.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/pwrseq.h`
- Purpose: macro DSL defining the RTL8188EE hardware power-transition sequences and their expected step counts.
- Important symbols/configuration: transition-step count macros, large transition macros like `RTL8188EE_TRANS_CARDEMU_TO_ACT`, `RTL8188EE_TRANS_ACT_TO_LPS`, `RTL8188EE_TRANS_LPS_TO_ACT`, `RTL8188EE_TRANS_END`, extern declarations for all flow arrays, and flow aliases such as `RTL8188EE_NIC_PWR_ON_FLOW`.
- Dependencies: depends on `pwrseqcmd.h` command encoding (`PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_BASEADDR_*`, masks, delays) and is consumed via `pwrseq.c` + `rtl_hal_pwrseqcmdparsing()`.
- Integration role: this is the chip’s declarative power-state program used by init, shutdown, suspend/resume, and firmware low-power entry/exit paths in `hw.c`.
- Risks: extremely hardware-specific magic offsets and masks with dense inline comments; header guard/comment naming still references `RTL8723E`, showing copy-forward maintenance. Any edit here has cross-state impact because the same macros underpin all lifecycle flows.
- Study notes: treat this as firmware-like data, not ordinary C logic. The comments beside each tuple are the main aid for understanding what each register write/poll step is trying to accomplish.
