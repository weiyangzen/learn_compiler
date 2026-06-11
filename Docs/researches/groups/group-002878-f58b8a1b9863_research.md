## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.c`
Purpose: main PHY-layer implementation for RTL8821AE/RTL8812AE. It owns BB/RF register access, MAC/BB/RF bring-up from table data, channel/bandwidth switching, per-rate TX power construction, IQ calibration, scan-time PHY pauses, and RF power-state transitions.

Important symbols/configuration:
- `rtl8821ae_phy_query/set_bb_reg`, `rtl8821ae_phy_query/set_rf_reg`: masked register helpers; RF access is serialized with `rtlpriv->locks.rf_lock`.
- `__rtl8821ae_phy_config_with_headerfile()`: generic interpreter for table-driven init arrays, including simple conditional blocks via `_rtl8821ae_check_positive()`.
- `_rtl8821ae_phy_bb8821a_config_parafile()`: init pipeline for tx-power limits, baseband tables, per-rate offsets, AGC table, and efuse-driven regulatory handling.
- `rtl8821ae_phy_switch_wirelessband()`, `rtl8821ae_phy_set_bw_mode_callback()`, `rtl8821ae_phy_sw_chnl_callback()`: reprogram BB/RF/RFE state for 2.4G vs 5G, 20/40/80 MHz, and channel changes.
- TX-power path is data-heavy: `_rtl8821ae_store_tx_power_by_rate()`, `_rtl8821ae_phy_store_txpower_by_rate_base()`, `_rtl8821ae_phy_convert_txpower_dbm_to_relative_value()`, `_rtl8812ae_phy_convert_txpower_limit_to_power_index()`, `_rtl8821ae_get_txpower_index()`.
- Calibration path is mostly 8821A-only here: `_rtl8821ae_phy_iq_calibrate()` plus many `_rtl8821ae_iqk_*` helpers; `rtl8812ae_phy_iq_calibrate()` is an empty stub.

Dependencies/integration:
- Pulls chip-wide state from `rtl_priv`, `rtl_phy`, `rtl_hal`, `rtl_efuse`, `rtl_dm`, `rtl_mac`, PCI TX rings, and cfg ops.
- Consumes register/bit definitions from `reg.h`, power tables/header arrays from `table.h`, RF helpers from `rf.h`, and coexist/PS hooks from neighboring rtlwifi code.
- Uses efuse/autoload values to derive crystal cap, RFE settings, tx-power bases, regulatory limits, and band-specific defaults.

Risks:
- `_rtl8812ae_phy_get_txpower_limit()` has a suspicious 5G non-WW lookup: `txpwr_limit_5g[regu][chnl][sec][chnl][rf_path]` uses `chnl` twice and appears to skip bandwidth indexing.
- `RT_CANNOT_IO(hw)` gates many unsafe accesses, but in `phy.h` it is hardcoded to `false`, so these checks currently never suppress I/O.
- Several features are stubbed or partial: `rtl8812ae_phy_iq_calibrate()`, `rtl8821ae_phy_lc_calibrate()`, and many RF-path cases only handle A/B.
- The file mixes RTL8821AE and RTL8812AE behavior heavily; many branches depend on `hw_type`, `version`, and `rfe_type`, so cross-chip regressions are easy.

Study notes:
- Read this file in layers: register helpers -> table parser -> tx-power table parsing -> channel/bandwidth switching -> IQK/power state.
- The “PG header” flow does not directly write hardware; it first captures per-rate data into `rtlphy->tx_power_by_rate_offset`, then later derives relative offsets and limits.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.h`
Purpose: local PHY header exporting the RTL8821AE/RTL8812AE PHY API plus local constants, layout structs, and small enums used by `phy.c`.

Important symbols/configuration:
- Power/index constants: `MAX_TX_COUNT`, `TX_1S..TX_4S`, `MAX_POWER_INDEX`, `MAX_DOZE_WAITING_TIMES_9x`.
- Calibration-related sizing macros: `IQK_*`, `APK_*`, `RF6052_MAX_PATH`, `TARGET_CHNL_NUM_2G_5G_8812`.
- Data layout structs: `efuse_contents`, `tx_power_struct`, antenna selection bitfields.
- Public entry points include config (`rtl8821ae_phy_mac_config`, `rtl8821ae_phy_bb_config`, `rtl8821ae_phy_rf_config`), runtime control (`rtl8821ae_phy_set_bw_mode`, `rtl8821ae_phy_sw_chnl`, `rtl8821ae_phy_set_rf_power_state`), calibration, and tx-power helpers.

Dependencies/integration:
- Declares interfaces used by the rest of the driver; relies on shared rtlwifi types like `struct ieee80211_hw`, `enum radio_path`, `enum io_type`, and `enum rf_pwrstate`.
- Keeps local chip-specific constants close to the implementation, especially efuse offsets and per-chip path/channel sizing.

Risks:
- `RT_CANNOT_IO(hw)` is defined as `false`, which disables the protective conditionals used throughout `phy.c`.
- `IQK_ADDA_REG_NUM` is defined twice; harmless if identical, but it is a maintenance smell.
- Several enum/struct members are only meaningful if external tables and rate/path constants match exactly; comments warn that `MAX_TX_COUNT` must stay `4`.

Study notes:
- This header is mostly a map of the invariants that `phy.c` assumes.
- The exported API makes the file boundary clear: init/config, tx power, calibration, channel/BW changes, and RF power transitions.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/pwrseq.c`
Purpose: materializes power-sequence command arrays for RTL8812 and RTL8821A. These arrays are pure data; another layer parses them and performs register writes/delays/polling.

Important symbols/configuration:
- Per-chip flows are instantiated for power-on, radio-off, card disable/enable, suspend/resume, HW power-down, and LPS enter/leave.
- Each array length is sized from `*_STEPS` macros in `pwrseq.h`, then filled by macro-expanded command lists such as `RTL8821A_TRANS_CARDEMU_TO_ACT`.

Dependencies/integration:
- Depends on `struct wlan_pwr_cfg` and command encoding from `../pwrseqcmd.h`.
- The driver’s power-management code can select a chip-specific flow symbol like `rtl8821A_power_on_flow` or `rtl8812_suspend_flow` and feed it to a generic sequencer.

Risks:
- Because everything is macro-expanded data, mismatches between step-count macros and macro bodies would be hard to spot here.
- There is no runtime validation in this file; correctness relies entirely on `pwrseq.h` definitions.

Study notes:
- Treat this file as the data instantiation companion to `pwrseq.h`.
- The interesting logic is not here; it is in the command definitions and in the consumer that interprets `wlan_pwr_cfg`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/pwrseq.h`
Purpose: defines the power-state transition programs for RTL8812 and RTL8821A as macro-encoded `wlan_pwr_cfg` command sequences, plus exported flow aliases for PCIe use.

Important symbols/configuration:
- Step-count macros (`RTL8812_TRANS_*_STEPS`, `RTL8821A_TRANS_*_STEPS`) dimension the arrays built in `pwrseq.c`.
- Transition macros encode register offset, cut/fab/interface mask, base, command type, bitmask, and value for states like `CARDEMU`, `ACT`, `SUS`, `PDN`, and `LPS`.
- Alias macros (`RTL8821A_NIC_PWR_ON_FLOW`, `RTL8812_NIC_LPS_ENTER_FLOW`, etc.) give the rest of the driver chip-specific symbolic entry points.

Dependencies/integration:
- Uses `PWR_*` command/mask definitions from `pwrseqcmd.h`.
- Includes BT coexist header, reflecting that some sequencing choices are interface/coexistence-sensitive.
- Central to low-level PM bring-up/tear-down: it defines what the generic power-sequence executor will do.

Risks:
- These transitions are register-accurate recipes; any stale bit assignment or interface mask mistake can brick bring-up or suspend/resume.
- Comments indicate differing USB/SDIO/PCIe behavior inside the same macro bodies; wrong interface selection in the caller would execute the wrong subset.
- The macros are large and repetitive, so review/debug is difficult.

Study notes:
- Read by state machine: `CARDEMU <-> ACT`, `CARDEMU <-> SUS`, `CARDEMU <-> PDN`, `ACT <-> LPS`.
- The header doubles as documentation for chip power architecture; `pwrseq.c` is just the concrete array export.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/reg.h`
Purpose: chip register/bitfield catalog for RTL8821AE/RTL8812AE. It defines MAC, BB, RF, efuse, DMA, interrupt, queue, and calibration register addresses and masks consumed across the driver.

Important symbols/configuration:
- MAC/system register map: `REG_SYS_*`, `REG_CR`, `REG_HIMR/HISR`, DMA/queue registers, beacon/EDCA/security/WoWLAN blocks.
- Efuse/eeprom constants: offsets like `EEPROM_MAC_ADDR`, `EEPROM_XTAL_8821AE`, default power/calibration constants, board/channel-plan IDs.
- BB/RF map used heavily by `phy.c`: `RA_LSSIWRITE_8821A`, `RA/RB_PIREAD`, `RRFMOD`, `RADC_BUF_CLK`, `RTXAGC_*`, `RA/RB_TXSCALE`, `RF_CHNLBW`, `RF_APK`, masks like `MASKDWORD`, `RFREG_OFFSET_MASK`, `BMASKRFEINV`.
- Interrupt/status/queue control bits, TSF/beacon fields, RX filter flags, CAM/security bits, and rate masks are all centralized here.

Dependencies/integration:
- This header is the contract between higher-level driver logic and hardware programming.
- `phy.c`, power-sequencing code, and likely MAC/RX/TX/efuse code all depend on these symbolic addresses and masks instead of hardcoding literals.

Risks:
- The file contains duplicated or overlapping definitions (`REG_USB_*`, some bit names, `MAX_MSS_DENSITY_*`, `EEPROM_DEFAULT_LEGACYHTTXPOWERDIFF`), which raises maintenance risk.
- A large portion is flat macro space with few guardrails; typo-level mistakes in consumers can silently hit the wrong register or field.
- Some names are legacy/generic and reused across chips, so semantic drift between chip variants is possible.

Study notes:
- For PHY work, the highest-value clusters are BB/RF pages (`0x800`-`0xeff`), TX AGC blocks, RF register numbers, and efuse offsets.
- This file is best used as a lookup table while tracing `phy.c`; it is not organized by subsystem abstraction, only by hardware register layout.
