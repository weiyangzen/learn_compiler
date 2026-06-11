## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.h`
- Purpose: descriptor/firmware-info ABI header for RTL8723E TX/RX rings. It defines descriptor sizes, bitfield accessors, packed hardware layouts, and the public TRX entry points used by a driver implementation.
- Important symbols: `TX_DESC_SIZE`, `RX_DESC_SIZE`, `TX_DESC_NEXT_DESC_OFFSET`; many `set_tx_desc_*` / `get_rx_desc_*` helpers built on `le32p_replace_bits()` and `le32_get_bits()`; packed structs `rx_fwinfo_8723e`, `tx_desc_8723e`, `rx_desc_8723e`.
- Dependencies: Linux endian/bit helpers (`__le32`, `cpu_to_le32`, `GENMASK`, `BIT`), mac80211 types in function prototypes (`ieee80211_hw`, `ieee80211_hdr`, `ieee80211_tx_info`, `ieee80211_rx_status`, `ieee80211_sta`, `sk_buff`), and rtlwifi-private types (`rtl_tcb_desc`, `rtl_stats`).
- Integration role: this is the contract between software descriptor filling/parsing code and device DMA/firmware. `clear_pci_tx_desc_content()` intentionally preserves the next-descriptor pointer area when the caller passes a full descriptor size.
- Risks: packed C bitfield structs are hardware-documentation aids, but the real stable ABI is the explicit accessor helpers; relying on bitfield layout directly would be brittle. Descriptor address setters use `u32`, so this view is strictly 32-bit DMA-address centric in the visible code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/Makefile`
- Purpose: Kbuild fragment for the `rtl8723be` PCI driver.
- Important symbols: `rtl8723be-objs` aggregates `dm.o fw.o hw.o led.o phy.o pwrseq.o rf.o sw.o table.o trx.o`; `obj-$(CONFIG_RTL8723BE) += rtl8723be.o`.
- Dependencies: standard kernel Kbuild naming convention; object list shows the driver is split into DM, firmware, hardware init, PHY/RF, power sequencing, tables, software glue, and TX/RX code.
- Integration role: enables the whole driver only when `CONFIG_RTL8723BE` is set.
- Study notes: this manifest is useful for mapping control flow across modules; `trx.o`, `rf.o`, `sw.o`, and `table.o` are referenced but not included in the prompt.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/def.h`
- Purpose: compact shared constants header for queue selectors, channel-offset enums, chip ID bits, and descriptor rate codes.
- Important symbols: `HAL_PRIME_CHNL_OFFSET_*`, `RX_MPDU_QUEUE`, `CHIP_8723B`, `NORMAL_CHIP`, `CHIP_VENDOR_SMIC`, `EXT_VENDOR_ID`; `enum rtl_desc_qsel`; `enum rtl_desc8723e_rate` for CCK/OFDM/MCS rates.
- Dependencies: kernel `BIT()` macro; consumers include PHY/DM/HW code for rate/power/channel decisions.
- Integration role: provides cross-module symbolic values for descriptor programming and chip-version detection.
- Risks/study notes: the rate enum name still says `8723e` although this directory is `8723be`, which suggests code reuse across close chip families and is worth keeping in mind while tracing descriptor/rate logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.c`
- Purpose: dynamic-mechanism engine for runtime tuning: DIG, false-alarm tracking, RSSI monitoring, rate adaptation thresholds, EDCA turbo, TX power tracking, dynamic EDCCA, and CFO/ATC handling.
- Important symbols/configuration:
  - Static tuning tables: `ofdmswing_table`, `cckswing_table_ch1ch13`, `cckswing_table_ch14`, `edca_setting_dl`, `edca_setting_ul`.
  - Init path: `rtl8723be_dm_init()` seeds DIG, RA mask policy, EDCA, dynamic BB power save, dynamic TX power, TX power tracking, and ATC.
  - Watchdog path: `rtl8723be_dm_watchdog()` is the periodic orchestrator gated by RF/power-save state.
  - Key routines: `rtl8723be_dm_dig()`, `rtl8723be_dm_false_alarm_counter_statistics()`, `rtl8723be_dm_check_rssi_monitor()`, `rtl8723be_dm_refresh_rate_adaptive_mask()`, `rtl8723be_dm_check_edca_turbo()`, `rtl8723be_dm_txpower_tracking_callback_thermalmeter()`, `rtl8723be_dm_dynamic_atc_switch()`.
- Dependencies: heavy use of shared rtlwifi helpers (`rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_write_byte`, `rtl_find_sta`, `rtl8723be_fill_h2c_cmd`), DM state in `struct rtl_priv`, BT coexistence hooks, and register constants from `reg.h`/`dm.h`.
- Integration role: this is the main closed-loop runtime adaptation layer. It feeds firmware RSSI reports, updates rate tables through `cfg->ops->update_rate_tbl`, triggers IQK/LCK recalibration through PHY callbacks, and rewrites BB/MAC thresholds.
- Risks:
  - Many thresholds and register values are fixed magic constants with chip-specific assumptions.
  - Several routines rely on shared mutable counters and static locals (`last_txok_cnt`, `last_rxok_cnt`), so behavior is stateful across watchdog invocations.
  - Busy hardware interactions occur under locks or watchdog context; regressions here can destabilize link quality rather than fail fast.
- Study notes: start from `rtl8723be_dm_watchdog()`, then expand each called routine. The TX-power path crosses into `phy.c`; RSSI/RA mask updates cross into `hw.c` H2C rate-mask programming.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.h`
- Purpose: DM register map, thresholds, enums, and function declarations shared across the BE driver.
- Important symbols: extensive `DM_REG_*` BB/MAC/RF addresses; DIG thresholds (`DM_DIG_FA_TH*`), table sizes, RATR states, TX power tracking constants, ATC thresholds, and `enum pwr_track_control_method`.
- Dependencies: kernel bit macros, rtlwifi structs, and NL80211 mode constants in the `GET_UNDECORATED_AVERAGE_RSSI` macro.
- Integration role: centralizes the numeric contract that `dm.c` uses when sampling counters and tuning PHY/MAC registers.
- Risks/study notes:
  - The `GET_UNDECORATED_AVERAGE_RSSI` macro references field names that do not match the naming style seen in `dm.c`; worth checking against the actual `struct rtl_priv` definition outside this prompt.
  - `ATC_STATUS_OFF` is commented as “enable” and `ATC_STATUS_ON` as “disable”, so the semantic naming is inverted relative to comments/register meaning.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.c`
- Purpose: firmware command transport and firmware-facing control helpers: H2C submission, power-mode commands, media-status reporting, reserved-page download, and P2P power-save offload.
- Important symbols:
  - `_rtl8723be_fill_h2c_command()` is the core mailbox writer with `last_hmeboxnum`, `h2c_lock`, polling on `REG_HMETFR`, and support for 1-7 byte commands.
  - Public wrappers: `rtl8723be_fill_h2c_cmd()`, `rtl8723be_set_fw_pwrmode_cmd()`, `rtl8723be_set_fw_media_status_rpt_cmd()`, `rtl8723be_set_fw_rsvdpagepkt()`, `rtl8723be_set_p2p_ps_offload_cmd()`.
  - Static `reserved_page_packet[]` embeds canned beacon/PS-Poll/null/probe-response/QoS-null frames.
- Dependencies: `fw.h` H2C IDs/macros, MAC/association state from `rtl_mac`, power-save state from `rtl_ps_ctl`, BT-coexist callbacks, skb allocation and the lower-layer `rtl_cmd_send_packet()`.
- Integration role: bridges driver policy to firmware behavior. `dm.c` uses it for RSSI reports; `hw.c` uses it for FW power mode, join-BSS report, keep-alive, reserved pages, and P2P PS offload.
- Risks:
  - Busy-wait polling with `udelay()` around firmware mailboxes and status bits can stall if firmware wedges.
  - `reserved_page_packet[]` is static template data patched in place before transmission; correctness depends on field offsets/macros being exact.
  - Error handling mostly logs and returns; mailbox starvation or FW non-response can silently degrade features.
- Study notes: the most important path is H2C box selection plus the 4-byte/extended-box split; that explains how the rest of the driver communicates with firmware.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.h`
- Purpose: firmware/H2C protocol definitions and packing macros for the BE driver.
- Important symbols: firmware image size/address constants; RPWM/LPS state macros; `enum rtl8723b_h2c_cmd`; H2C field setters such as `SET_H2CCMD_PWRMODE_PARM_*`, `SET_H2CCMD_MSRRPT_PARM_*`, `SET_H2CCMD_RSVDPAGE_LOC_*`; public FW helper prototypes.
- Dependencies: kernel bit helpers, byte bitfield helpers like `u8p_replace_bits()`, and the corresponding implementation in `fw.c`.
- Integration role: this is the driver-side encoding layer for firmware mailbox messages.
- Risks/study notes:
  - `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice identically; harmless in practice but a maintenance smell.
  - H2C setter macros write raw bytes into caller-provided buffers, so buffer-length discipline in callers matters.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.c`
- Purpose: core MAC/PCI hardware bring-up and teardown, register access dispatch, EEPROM parsing, interrupt control, rate-mask programming, security CAM programming, BT coexist bootstrap, and assorted device policy hooks.
- Important symbols/configuration:
  - Init/power flow: `rtl8723be_hw_init()`, `_rtl8723be_init_mac()`, `_rtl8723be_llt_table_init()`, `_rtl8723be_poweroff_adapter()`, `_rtl8723be_reset_pcie_interface_dma()`.
  - HW register dispatchers: `rtl8723be_get_hw_reg()` and `rtl8723be_set_hw_reg()` implement many `HW_VAR_*` operations, including RPWM/FW-LPS and H2C-triggered actions.
  - EEPROM/board parsing: `_rtl8723be_read_chip_version()`, `_rtl8723be_read_power_value_fromprom()`, `_rtl8723be_read_txpower_info_from_hwpg()`, `_rtl8723be_read_adapter_info()`, `rtl8723be_read_eeprom_info()`.
  - Runtime control: `rtl8723be_update_hal_rate_tbl()`, `rtl8723be_set_network_type()`, `rtl8723be_set_key()`, `rtl8723be_gpio_radio_on_off_checking()`, interrupt helpers, beacon/QoS helpers.
- Dependencies: nearly every subsystem visible in the prompt: firmware (`fw.c`), PHY (`phy.c`), DM, LED, CAM, EFUSE, power-sequence scripts, PCI rings, BT coexistence ops, and shared rtlwifi ops tables.
- Integration role: this is the top-level hardware backend behind mac80211/rtlwifi ops. Other modules tune behavior, but `hw.c` owns sequencing, register plumbing, and per-device configuration/state persistence.
- Risks:
  - Heavy reliance on magic register values and strict ordering; bugs here usually brick init/resume rather than degrade gracefully.
  - Several code paths use polling loops and ad hoc recovery for DMA hang / firmware clock state.
  - EEPROM parsing contains many OEM-specific tables and signed-nibble conversions; easy place for board-specific regressions.
  - Security-key programming branches on mode/key type with direct CAM slot management; subtle correctness issues would affect connectivity/security.
- Study notes: follow `rtl8723be_hw_init()` first, then `rtl8723be_set_hw_reg()` because many other modules call through that dispatcher instead of touching hardware directly.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.h`
- Purpose: public hardware-layer API for the BE driver.
- Important symbols: prototypes for init/disable/interrupt/beacon/QoS/channel/rate/security/BT-coexist functions and HW register dispatchers.
- Dependencies: rtlwifi core types (`ieee80211_hw`, `rtl_int`, `ieee80211_sta`, `nl80211_iftype`).
- Integration role: defines what the rest of rtlwifi can call into this hardware backend.
- Study notes: the header is thin; use it as an index into `hw.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/led.c`
- Purpose: software LED control for RTL8723BE.
- Important symbols: `rtl8723be_sw_led_on()`, `rtl8723be_sw_led_off()`, `_rtl8723be_sw_led_control()`, `rtl8723be_led_control()`.
- Dependencies: register constants from `reg.h`, LED pin/action enums from shared rtlwifi headers, and `rtlpriv->ledctl.led_opendrain`.
- Integration role: `hw.c` and higher-level ops use this to reflect link/power state.
- Risks: raw register bit-twiddling varies by pin and open-drain mode; unsupported pins just log. The policy layer intentionally suppresses many LED actions while RF is off for power-save reasons.
- Study notes: only `LED_PIN_LED0` and `LED_PIN_LED1` are materially implemented.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/led.h`
- Purpose: LED control API declaration.
- Important symbols: prototypes for on/off/control entry points.
- Integration role: small façade over `led.c`.
- Study notes: no policy or constants live here; the behavior is entirely in `led.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.c`
- Purpose: PHY/RF control plane: MAC/BB/RF table programming, TX-power derivation, channel/bandwidth switching, scan-time IO overrides, IQK/LCK calibration, and RF power-state transitions.
- Important symbols/configuration:
  - Register accessors: `rtl8723be_phy_query_rf_reg()`, `rtl8723be_phy_set_rf_reg()`.
  - Bring-up loaders: `rtl8723be_phy_mac_config()`, `rtl8723be_phy_bb_config()`, `rtl8723be_phy_rf_config()`, plus the header-table walkers `_rtl8723be_phy_config_*`.
  - TX power: `_rtl8723be_store_tx_power_by_rate()`, `phy_txpower_by_rate_config()`, `_rtl8723be_get_txpower_index()`, `rtl8723be_phy_set_txpower_level()`.
  - Channel/bandwidth: `rtl8723be_phy_set_bw_mode[_callback]()`, `rtl8723be_phy_sw_chnl[_callback]()`, `_rtl8723be_phy_sw_chnl_step_by_step()`.
  - Calibration: `rtl8723be_phy_iq_calibrate()`, `_rtl8723be_phy_iq_calibrate()`, path-A/B IQK helpers, `rtl8723be_phy_lc_calibrate()`.
  - RF power state: `rtl8723be_phy_set_rf_power_state()`.
- Dependencies: `def.h` rate enums, BB/RF register names from `reg.h`, table arrays from `table.h`, shared `rtl8723com` helper routines, and mutable state in `struct rtl_phy`, `struct rtl_efuse`, and `struct rtl_priv`.
- Integration role: this module translates EEPROM power data, static configuration arrays, and runtime DM requests into concrete BB/RF register writes. DM and HW both depend on it heavily.
- Risks:
  - Very register- and sequence-sensitive; most helpers assume exact silicon behavior and timing.
  - Calibration code uses repeated “magic” register programs and heuristic result comparison; failures are logged but not deeply diagnosed.
  - The config-table parser supports conditional blocks encoded in arrays; debugging requires understanding both array data and `_rtl8723be_check_positive()`.
  - RF power-state transitions wait on outstanding TX queues and mix MAC/BB/RF state, so race handling matters.
- Study notes: divide study into four lanes: table loading, TX-power computation, channel/bandwidth switching, and calibration. Those are mostly separable.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.h`
- Purpose: PHY constants, enums, and exported API declarations.
- Important symbols: TX-count/power limits, command-array sizes, IQK/LCK constants, table/config enums, and prototypes for PHY init/config/switch/calibration/power-state functions.
- Dependencies: shared rtlwifi enums (`radio_path`, `io_type`, `rf_pwrstate`, `nl80211_channel_type`).
- Integration role: the rest of the driver uses this header as the stable PHY control surface.
- Risks/study notes: many constants are hard-coded to chip-family assumptions (`MAX_TX_COUNT` comment explicitly warns changing it breaks EEPROM parsing).

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.c`
- Purpose: instantiates power-sequence script arrays for the RTL8723B PCIe path.
- Important symbols: `rtl8723B_power_on_flow`, `rtl8723B_radio_off_flow`, `rtl8723B_card_disable_flow`, `rtl8723B_card_enable_flow`, `rtl8723B_suspend_flow`, `rtl8723B_resume_flow`, `rtl8723B_hwpdn_flow`, `rtl8723B_enter_lps_flow`, `rtl8723B_leave_lps_flow`.
- Dependencies: `struct wlan_pwr_cfg` plus the macro-expanded transition fragments from `pwrseq.h`/`pwrseqcmd.h`.
- Integration role: `hw.c` calls the generic power-sequence parser with these arrays during bring-up, suspend/resume, disable, and LPS transitions.
- Study notes: this file is pure data wiring; the actual semantics live in the macros and the parser implementation outside this prompt.
