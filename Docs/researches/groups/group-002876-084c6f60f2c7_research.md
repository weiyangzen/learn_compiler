## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.c`
This is the runtime “dynamic mechanism” engine for RTL8821AE/RTL8812AE: gain control, RSSI tracking, EDCA tuning, thermal/power compensation, CFO/ATC correction, IQ calibration, and a small 8812/8821 split for 2-stream vs 1-stream hardware. `rtl8821ae_dm_init()` seeds the state, and `rtl8821ae_dm_watchdog()` is the periodic orchestrator gated by RF/power-save state.

Important symbols/configuration:
- `txscaling_tbl` / `rtl8821ae_txscaling_table`: 37-entry BB swing tables indexed in 0.5 dB steps.
- `edca_setting_dl[]` / `edca_setting_ul[]`: peer-vendor-specific EDCA presets.
- Many `*_delta_swing_table_idx_*` arrays: temperature delta to power-index compensation tables, split by chip, band, path, and whether rate is CCK.
- `rtl8821ae_dm_txpower_track_adjust()`, `rtl8821ae_dm_clear_txpower_tracking_state()`, `rtl8821ae_dm_initialize_txpower_tracking_thermalmeter()`: establish and maintain thermal tracking baselines.
- `rtl8821ae_dm_dig()`: computes IGI from link state, RSSI floor, and false alarms.
- `rtl8821ae_dm_check_rssi_monitor()`: pushes RSSI/STBC context to firmware via `rtl8821ae_fill_h2c_cmd()`.
- `rtl8812ae_dm_txpower_tracking_callback_thermalmeter()` and `rtl8821ae_dm_txpower_tracking_callback_thermalmeter()`: the main compensation loops for 8812 and 8821 respectively.
- `rtl8821ae_hw_rate_to_mrate()`: descriptor-rate to management-rate translation used by tx-power logic.

Dependencies:
- Shared rtlwifi state containers (`rtl_priv`, `rtl_dm`, `rtl_hal`, `rtl_phy`, `rtl_mac`, `rtl_efuse`) and common register helpers from included core/base/phy headers.
- Firmware command path in `fw.c` for H2C RSSI reporting.
- PHY calibration/power helpers such as `rtl8821ae_phy_lc_calibrate()`, `rtl8821ae_phy_iq_calibrate()`, `rtl8821ae_phy_set_txpower_level_by_path()`, `rtl8812ae_do_iqk()`.

Integration role:
- Connects live PHY statistics and MAC link state to hardware register programming.
- Bridges firmware rate/C2H feedback into tx-power tracking via `rtl8821ae_dm_update_init_rate()`.
- Contains both chip variants in one file, with frequent `hw_type` branching.

Risks:
- Highly stateful code with many cached baselines; wrong initialization or missed reset would skew later compensation.
- Thermal tracking logic mixes signed and unsigned values (`s8 final_ofdm_swing_index`, index bounds, remnant offsets); off-by-one/boundary mistakes are easy here.
- 8812 and 8821 paths are similar but not identical; copy/paste drift is visible and raises regression risk when changing shared logic.
- `rtl8821ae_dm_watchdog()` serializes many controls behind one lock and power-state gate, so subtle ordering changes could affect behavior.

Study notes:
- Read this as a state machine around `rtlpriv->dm` and `rtlpriv->dm_digtable`, not as isolated helpers.
- Follow `rtl8821ae_dm_watchdog()` first, then drill into DIG, thermal tracking, and EDCA.
- The file is hardware-policy heavy: most “constants” are effectively tuning tables rather than generic algorithms.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.h`
This header is the DM register/tuning contract: register addresses, thresholds, enum values, and exported entry points for the dynamic-mechanism code in `dm.c`.

Important symbols/configuration:
- Antenna-selection constants: `MAIN_ANT`, `AUX_ANT`, and CG/TRX or CGCS mappings.
- Register map aliases such as `DM_REG_CCK_CCA_11AC`, `DM_REG_IGI_A_11AC`, `DM_REG_EDCA_BE_11N`.
- DIG/false-alarm thresholds: `DM_DIG_FA_TH0/TH1/TH2`, `DM_DIG_FA_UPPER/LOWER`.
- Rate-adaptation states: `DM_RATR_STA_INIT/HIGH/MIDDLE/LOW`.
- Thermal/power tracking limits: `TXSCALE_TABLE_SIZE`, `TXPWRTRACK_MAX_IDX`, `AVG_THERMAL_NUM_8812A`, `TXPWR_TRACK_TABLE_SIZE`, `MAX_PATH_NUM_8812A`, `MAX_PATH_NUM_8821A`.
- ATC/CFO tuning: `ATC_STATUS_*`, `CFO_THRESHOLD_XTAL`, `CFO_THRESHOLD_ATC`.
- `enum pwr_track_control_method` drives the BBSWING/TXAGC/MIX_MODE behavior used in `dm.c`.

Dependencies:
- Relies on common bit helpers/macros (`BIT`, `BIT_OFFSET_LEN_MASK_32`) and mac80211 interface-mode values referenced by `GET_UNDECORATED_AVERAGE_RSSI`.
- Exported prototypes tie directly into PHY/FW/runtime code paths elsewhere.

Integration role:
- Serves as the ABI between the driver core and the DM implementation.
- Encodes chip-specific numeric policy in preprocessor form, so callers do not need to duplicate register/threshold knowledge.

Risks:
- The header mixes 11N/11AC naming and 8812/8821-specific constants in one namespace, which increases misuse risk.
- Many register constants are raw literals; incorrect reuse across chips/bands would be hard to detect at compile time.
- The macro-heavy style hides types and side effects.

Study notes:
- Use this header as the legend for `dm.c`: most “magic values” there map back to names here.
- Distinguish carefully between path-count constants for 8812 (`2`) and 8821 (`1`).

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.c`
This file implements firmware lifecycle and firmware command transport: download/reset, H2C mailbox writes, reserved-page packet setup, WoWLAN/AOAC commands, P2P offload commands, and one C2H handler feeding rate info back into DM.

Important symbols/configuration:
- `_rtl8821ae_enable_fw_download()`, `_rtl8821ae_write_fw()`, `_rtl8821ae_fw_free_to_go()`: the download sequence, page writes, checksum polling, and ready handshake.
- `_rtl8821ae_fill_h2c_command()`: serialized mailbox writer using `rtlhal->last_hmeboxnum` and `rtlhal->h2c_setinprogress`.
- `rtl8821ae_fill_h2c_cmd()`: public wrapper that refuses commands until `fw_ready`.
- `rtl8821ae_firmware_selfreset()`: chip-specific MCU reset toggling `REG_RSV_CTRL+1` and `REG_SYS_FUNC_EN+1`.
- Power/WoWLAN commands: `rtl8821ae_set_fw_pwrmode_cmd()`, `rtl8821ae_set_fw_wowlan_mode()`, `rtl8821ae_set_fw_remote_wake_ctrl_cmd()`, `rtl8821ae_set_fw_keep_alive_cmd()`, `rtl8821ae_set_fw_disconnect_decision_ctrl_cmd()`, `rtl8821ae_set_fw_global_info_cmd()`.
- Reserved-page buffers: `reserved_page_packet_8821[]` and `reserved_page_packet_8812[]`, plus corresponding `rtl8821ae_set_fw_rsvdpagepkt()` / `rtl8812ae_set_fw_rsvdpagepkt()`.
- `rtl8821ae_c2h_ra_report_handler()`: converts firmware-reported rate and feeds `rtl8821ae_dm_update_init_rate()`.

Dependencies:
- Uses common register IO, skb allocation, packet injection (`rtl_cmd_send_packet`), firmware image pointers from `rtl_hal`, and shared MAC/PS/security state.
- Depends on H2C field macros from `fw.h`.
- Cross-calls into DM (`rtl8821ae_hw_rate_to_mrate`, `rtl8821ae_dm_update_init_rate`) and into coexistence logic for LPS decisions.

Integration role:
- This is the firmware boundary layer for the driver.
- It translates driver state into compact H2C command payloads and prepares firmware-owned reserved packets for PS/WoWLAN features.

Risks:
- Mailbox writes are timing-sensitive and rely on polling plus a shared in-progress flag; races or firmware stalls can strand commands.
- Firmware download error propagation is weak: `rtl8821ae_download_fw()` logs failures but still returns `0` at the end.
- Large static reserved-page templates are hard to audit and easy to corrupt with small edits.
- Several paths are chip-specific but share helpers and naming, so confusing 8812 vs 8821 packet geometry (512-byte vs 256-byte pages) is an obvious hazard.

Study notes:
- Start with `rtl8821ae_download_fw()` and `_rtl8821ae_fill_h2c_command()`; most other helpers are payload builders on top.
- The reserved-page setup is effectively binary tooling embedded as C arrays; page size and page index constants matter more than control flow.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.h`
This header defines the firmware-facing ABI for the driver: image layout constants, H2C command IDs, firmware power-state bitfields, and byte-packing macros for command payloads.

Important symbols/configuration:
- Firmware layout/timing: `FW_8821AE_SIZE`, `FW_8821AE_START_ADDRESS`, `FW_8821AE_PAGE_SIZE`, `FW_8821AE_POLLING_TIMEOUT_COUNT`.
- Firmware-header detection: `IS_FW_HEADER_EXIST_8812()` and `IS_FW_HEADER_EXIST_8821()`.
- H2C payload lengths: `H2C_8821AE_*_LENGTH` / `_LEN`.
- Firmware PS state encoding: `FW_PS_*`, `FW_PWR_STATE_ACTIVE`, `FW_PWR_STATE_RF_OFF`, and helper macros like `FW_PS_STATE(x)`.
- `enum rtl8821a_h2c_cmd`: command namespace for reserved-page, media report, power mode, WoWLAN, AOAC, RSSI, and P2P commands.
- Byte-packing macros such as `SET_H2CCMD_PWRMODE_PARM_*`, `SET_H2CCMD_RSVDPAGE_LOC_*`, `SET_8812_H2CCMD_REMOTE_WAKECTRL_ENABLE`, and AOAC reserved-page location setters.

Dependencies:
- Pulls in `def.h` for shared definitions and assumes access to helpers like `u8p_replace_bits`, `BIT`, and `GENMASK`.

Integration role:
- Centralizes firmware protocol details so `fw.c` can build commands without open-coded bit arithmetic.
- Also exposes the public firmware-control API used by other driver modules.

Risks:
- Macro setters operate on raw byte pointers with no type/size validation.
- Duplicate definitions are visible (`FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` appear twice), which can hide maintenance mistakes.
- `H2C_8821AE_P2P_PS_OFFLOAD = 024` is octal C syntax; numerically valid, but easy to misread.

Study notes:
- Treat this as the protocol map for `fw.c`.
- The most valuable reading path is: command enum -> payload length -> corresponding `SET_*` macros -> caller in `fw.c`.
