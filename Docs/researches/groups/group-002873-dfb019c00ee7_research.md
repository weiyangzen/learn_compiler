## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.c`
Purpose: main RTL8723AE hardware-control implementation for MAC bring-up, register programming, EEPROM/efuse parsing, interrupt control, media-state changes, security CAM handling, rate-table updates, BT coexist bootstrap, and power transitions.

Important symbols/configuration:
- `rtl8723e_get_hw_reg` / `rtl8723e_set_hw_reg`: large switchboards for `HW_VAR_*` control; they bridge mac80211/rtlwifi ops to MMIO registers and firmware H2C commands.
- `_rtl8712e_init_mac`, `_rtl8723e_hw_configure`, `_rtl8723e_llt_table_init`: core init path. LLT setup programs packet-buffer linked-list pages using `REG_LLT_INIT`, `REG_RQPN*`, `REG_TRXFF_BNDY`.
- `rtl8723e_hw_init`: full startup sequence: disable ASPM, power-on flow parse, firmware download, PHY/MAC/BB/RF config, RF calibration, security enable, BT init, PA bias/voltage tweaks from efuse.
- `_rtl8723e_read_adapter_info`, `_rtl8723e_read_txpower_info_from_hwpg`: decode efuse/EEPROM power tables, channel groups, OEM IDs, thermal/TSSI/regulatory data.
- `_rtl8723e_set_media_status`, `rtl8723e_set_network_type`, `rtl8723e_set_check_bssid`: map interface type/link state into `MSR`, beacon behavior, RCR CBSSID filtering.
- `rtl8723e_set_key`: programs CAM entries for pairwise/group/WEP/AP cases.

Dependencies:
- Heavy use of shared rtlwifi core helpers from included `../wifi.h`, `../pci.h`, `../cam.h`, `../ps.h`, `../efuse.h`, and 8723 common PHY/DM/FW helpers.
- Register constants from `reg.h`; power-sequence tables from `pwrseq.h`.
- Firmware-facing helpers like `rtl8723_download_fw`, `rtl8723e_set_fw_pwrmode_cmd`, `rtl8723e_fill_h2c_cmd`, `rtl8723e_set_p2p_ps_offload_cmd`.

Integration role:
- Backs most entries exposed through `rtl_hal_ops` in `sw.c`.
- Owns the adapter lifecycle from probe-time hardware init through shutdown/card disable.
- Connects PHY/RF config, LED behavior, security, efuse data, and BT coexist state into one device-specific layer.

Risks:
- Very stateful register sequencing; many magic values and order dependencies.
- Several hard-coded addresses outside named macros (`0x369`, `0x45D`, `0x394`, `0x606`, etc.) complicate auditing.
- Many bit/word casts through `u8 *val`/`u16 *val`/`u32 *val`; caller contract must be exact.
- OEM-ID matching and txpower tables are large, branchy, and easy to regress.
- `rtl8723e_suspend` / `rtl8723e_resume` are empty, so suspend behavior relies on higher layers and power-sequence plumbing elsewhere.

Study notes:
- Follow `rtl8723e_hw_init` first; it is the clearest execution spine.
- Then trace `set_hw_reg` cases used by power save, beaconing, and association.
- Tx power path spans EEPROM parsing here plus actual RF write logic in `phy.c`/`rf.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.h`
Purpose: public device-hardware header for RTL8723AE-specific ops.

Important symbols/configuration:
- Function prototypes for init, interrupt control, network type/QoS/beacon handling, channel access, RF on/off checking, security config, keys, BT coexist info, suspend/resume.
- `CHK_SVID_SMID` macro compares efuse subsystem IDs against literals.

Dependencies:
- Exposes types from rtlwifi/mac80211 (`struct ieee80211_hw`, `struct rtl_int`, `enum nl80211_iftype`, `struct ieee80211_sta`).

Integration role:
- Declares the entry points consumed by `sw.c`’s `rtl_hal_ops` table and by sibling source files.

Risks:
- Header guard name and API surface are simple, but the macro depends on a surrounding `rtlefuse` variable name, so it is context-sensitive.
- No inline documentation of which functions are lifecycle-critical versus optional.

Study notes:
- Use this as the API map for `hw.c`; almost every major hardware-facing capability is surfaced here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.c`
Purpose: software LED control for RTL8723AE.

Important symbols/configuration:
- `rtl8723e_sw_led_on` / `rtl8723e_sw_led_off`: manipulate `REG_LEDCFG1`, `REG_LEDCFG2`, and sometimes `REG_MAC_PINMUX_CFG`.
- `_rtl8723e_sw_led_control`: collapses higher-level `led_ctl_mode` values into on/off behavior.
- `rtl8723e_led_control`: suppresses most LED activity when RF is off for reasons stronger than normal power save.

Dependencies:
- Uses rtlwifi debug/logging, power-state tracking, and register definitions from `reg.h`.

Integration role:
- Invoked through `rtl_hal_ops.led_control`; also used indirectly from `hw.c` during media changes and card disable.

Risks:
- Behavior is intentionally minimal: many LED actions collapse to always-on.
- Open-drain handling changes pinmux state and is OEM-dependent via `rtlpriv->ledctl.led_opendrain`.

Study notes:
- LED policy is mostly in `hw.c`/OEM customization; this file is the low-level register manipulator.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/led.h`
Purpose: header for LED control functions.

Important symbols/configuration:
- Declares `rtl8723e_sw_led_on`, `rtl8723e_sw_led_off`, `rtl8723e_led_control`.

Dependencies:
- Consumed by `hw.c`, `sw.c`, `trx.c`.

Integration role:
- Small interface boundary between generic rtlwifi events and RTL8723AE LED register programming.

Risks:
- Header guard still uses `RTL92CE` naming, which signals copy-forward lineage and can confuse maintenance.

Study notes:
- No policy here; only function declarations.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.c`
Purpose: PHY/baseband/RF control layer, including BB/MAC table loading, bandwidth/channel switching, tx-power handling, IQK/LC calibration, scan-time DIG adjustments, and RF power-state transitions.

Important symbols/configuration:
- `rtl8723e_phy_query_rf_reg` / `rtl8723e_phy_set_rf_reg`: synchronized RF register access; can route to direct serial access or deprecated FW path.
- `rtl8723e_phy_mac_config`, `rtl8723e_phy_bb_config`, `rtl8723e_phy_rf_config`: load initialization tables and set core analog/BB/RF state.
- `_rtl8723e_phy_config_*_with_headerfile`: replay generated arrays from `table.c`.
- `store_pwrindex_diffrate_offset` and `_rtl8723e_phy_config_bb_with_pgheaderfile`: capture per-rate tx-power offsets into `rtlphy->mcs_txpwrlevel_origoffset`.
- `rtl8723e_phy_set_txpower_level`, `rtl8723e_phy_update_txpower_dbm`: compute/apply current tx power using efuse-derived tables.
- `rtl8723e_phy_set_bw_mode_callback`, `rtl8723e_phy_sw_chnl_callback`, `_rtl8723e_phy_sw_chnl_step_by_step`: bandwidth/channel reconfiguration state machines.
- `_rtl8723e_phy_iq_calibrate`, `rtl8723e_phy_iq_calibrate`, `_rtl8723e_phy_lc_calibrate`: RF calibration logic and result selection.
- `_rtl8723e_phy_set_rf_power_state` / `rtl8723e_phy_set_rf_power_state`: ERFON/ERFOFF/ERFSLEEP transitions, including NIC disable path and TX-queue drain wait.

Dependencies:
- Shared rtl8723 common helpers for RF serial access, BB access, calibration register save/restore, tx-power conversions, command-array helpers.
- Static config arrays from `table.h`.
- Power-state interaction with PCI tx rings and rtlwifi power-save state.

Integration role:
- Called during hardware init from `hw.c`, during scan/channel changes from `sw.c` hal ops, and during power transitions.
- Bridges static PHY tables plus runtime dynamic management.

Risks:
- Many timing-sensitive delays (`udelay`, `mdelay`) and magic calibration constants.
- Table replay code treats sentinel values (`0xfe`..`0xf9`) as delay markers inline with register/value arrays.
- `rtl8723e_phy_set_bw_mode` ignores `ch_type` and only uses preexisting `rtlphy->current_chan_bw`; caller must set state elsewhere.
- IQK/LC code is fragile and hardware-version-sensitive.
- The FW RF write path is stubbed as deprecated warning only.

Study notes:
- Start with config loaders, then tx-power functions, then channel/bandwidth switching, then calibration.
- Pay attention to how `rtlphy` caches state (`rfreg_chnlval`, `current_chan_bw`, `mcs_txpwrlevel_origoffset`, backups).

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.h`
Purpose: declarations and constants for PHY/RF control.

Important symbols/configuration:
- Limits and dimensions: `MAX_PRECMD_CNT`, `MAX_RFDEPENDCMD_CNT`, `MAX_DOZE_WAITING_TIMES_9x`, `MAX_TXPWR_IDX_NMODE_92S`, `RF6052_MAX_PATH`.
- Calibration constants: `IQK_*`, `MAX_TOLERANCE`, `APK_*`.
- EEPROM/thermal/channel-plan offset constants grouped as `CT_OFFSET_*`.
- Data structures: `struct efuse_contents`, `struct tx_power_struct`, antenna selection bitfields.
- Function prototypes for RF/BB/MAC config, tx power, scan backup, bandwidth/channel switch, calibration, IO commands, RF power state.

Dependencies:
- Uses shared enums like `enum radio_path`, `enum io_type`, `enum rf_pwrstate`.

Integration role:
- Defines the internal state layout expected by `phy.c`/`rf.c` and table loading logic.

Risks:
- Duplicate macro definitions (`IQK_ADDA_REG_NUM`, `IQK_DELAY_TIME`) indicate copy/paste drift.
- Prototype typo `rtl92c_phy_config_rf_with_feaderfile` mismatches implementation name; likely unused but worth noting.
- Header guard uses `RTL92C` naming, another lineage artifact.

Study notes:
- Best used as a glossary for PHY constants before reading `phy.c`/`rf.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.c`
Purpose: concrete power-sequence tables for RTL8723A/8723E state transitions.

Important symbols/configuration:
- Defines `struct wlan_pwr_cfg` arrays:
  - `rtl8723A_power_on_flow`
  - `rtl8723A_radio_off_flow`
  - `rtl8723A_card_disable_flow`
  - `rtl8723A_card_enable_flow`
  - `rtl8723A_suspend_flow`
  - `rtl8723A_resume_flow`
  - `rtl8723A_hwpdn_flow`
  - `rtl8723A_enter_lps_flow`
  - `rtl8723A_leave_lps_flow`

Dependencies:
- Macros from `pwrseq.h` and generic parser logic from `../pwrseqcmd.h`.

Integration role:
- `hw.c` invokes `rtl_hal_pwrseqcmdparsing(..., RTL8723_NIC_*_FLOW)` to execute these declarative sequences.

Risks:
- Pure data, but correctness depends entirely on parser semantics and exact step ordering.
- Naming uses `8723A` while driver is `8723ae`; the silicon family is shared but that naming can obscure scope.

Study notes:
- Read alongside `pwrseq.h` macro expansions; this file mostly instantiates those macro-defined scripts.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.h`
Purpose: macro-encoded power-state transition scripts and exported aliases for the parser.

Important symbols/configuration:
- Documents six hardware states: `POFF`, `PDN`, `CARDEMU`, `ACT`, `LPS`, `SUS`.
- Step-count macros such as `RTL8723A_TRANS_CARDEMU_TO_ACT_STEPS`.
- Transition macro bodies: `RTL8723A_TRANS_CARDEMU_TO_ACT`, `...ACT_TO_CARDEMU`, `...ACT_TO_LPS`, `...LPS_TO_ACT`, etc.
- Flow aliases used by driver code: `RTL8723_NIC_PWR_ON_FLOW`, `RTL8723_NIC_DISABLE_FLOW`, `RTL8723_NIC_LPS_ENTER_FLOW`, etc.

Dependencies:
- Requires `struct wlan_pwr_cfg` and command constants from `../pwrseqcmd.h`.

Integration role:
- Serves as a declarative ABI between chipset-specific sequencing and the generic `rtl_hal_pwrseqcmdparsing` executor.

Risks:
- Macro-heavy encoding is hard to review and easy to mis-edit.
- Comments mix offsets/bit descriptions with command tuples; the tuples are the real source of truth.
- Some arrays allocate using `*_ACT_TO_CARDEMU_STEPS + *_CARDEMU_TO_PDN_STEPS` even when the sequence body differs; consumers rely on explicit end marker anyway.

Study notes:
- Useful for auditing suspend/LPS/NIC-disable behavior without tracing imperative C.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/reg.h`
Purpose: master register map and bitfield constant header for RTL8723AE MAC/BB/RF/EFUSE/interrupt/security domains.

Important symbols/configuration:
- MMIO register addresses: `REG_*` spans system control, DMA, queue descriptors, beacon timing, security CAM, BB, RF, USB/PCI glue.
- Network mode/rate/interrupt constants: `MSR_*`, `RATR_*`, `RATE_*`, `PHIMR_*`, `IMR_*`.
- Security constants: `CAM_*`, `SCR_*`, `TOTAL_CAM_ENTRY`.
- EEPROM/efuse constants: offsets, defaults, OEM IDs, channel plans.
- Power and clock bits: `FEN_*`, `APFM_*`, `SUS_HOST`, `TRP_VAUX_EN`, `BT_FUNC`.
- BB/RF register offsets and masks used throughout PHY/RF code.

Dependencies:
- Used almost everywhere in this subset.

Integration role:
- This is the hardware programming vocabulary for the entire driver.
- Also encodes many cross-layer policy constants such as interrupt masks, tx-power defaults, and CAM semantics.

Risks:
- Extremely dense and partly duplicated; repeated macro names/defaults increase maintenance risk.
- Contains some aliasing and overlapping naming (`RCR_*` and shorter aliases like `AAP`, `ACF`, etc.).
- Magic numeric hardware contract; any divergence from silicon docs is hard to detect here.

Study notes:
- Split mentally into domains: system/power, TX/RX DMA, beacon/QoS, security, efuse, BB, RF.
- Many hard-coded addresses in `.c` files could potentially be replaced by missing macros from here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.c`
Purpose: RF6052-specific RF bandwidth and transmit-power programming, plus RF parameter-table loading.

Important symbols/configuration:
- `rtl8723e_phy_rf6052_set_bandwidth`: toggles RF channel/bandwidth register bits for 20 vs 40 MHz.
- `rtl8723e_phy_rf6052_set_cck_txpower` and `rtl8723e_phy_rf6052_set_ofdm_txpower`: compute BB tx-AGC register writes from efuse power levels, original offsets, regulatory mode, bandwidth, and dynamic high-power throttling.
- `rtl8723e_phy_get_power_base`, `get_txpower_writeval_by_reg`, `_rtl8723e_write_ofdm_power_reg`: staged helpers for building per-rate txpower words.
- `rtl8723e_phy_rf6052_config` / `_rtl8723e_phy_rf6052_config_parafile`: choose RF path count and load path A/B radio tables.

Dependencies:
- Consumes `rtlphy` state populated by `phy.c` and `hw.c` efuse parsing.
- Uses BB/RF accessors and `RTL8723E_RADIOA_1TARRAY` from `table.c`.

Integration role:
- Final hardware writer for tx power and RF radio initialization.
- Called from init and whenever txpower/channel state changes.

Risks:
- Regulatory behavior branches (`eeprom_regulatory` 0..3) materially change written values.
- Dynamic BT high-power reductions are applied as whole-word decrements, assuming byte-packed power indices remain valid.
- Only path A table exists in this subset; path B config path is structurally present but backed by same helper.

Study notes:
- Read after `phy.c` tx-power index preparation; this file turns cached power math into actual BB/RF register writes.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.h`
Purpose: small public header for RF6052-specific functions.

Important symbols/configuration:
- `RF6052_MAX_TX_PWR` cap.
- Prototypes for RF bandwidth setting, CCK/OFDM txpower programming, and RF config.

Dependencies:
- Used by `phy.c` and possibly other RTL8723AE modules.

Integration role:
- Minimal interface between generic PHY code and RF6052-specific backend.

Risks:
- Very thin; most semantics are implicit in implementation.

Study notes:
- Serves mostly as an index into `rf.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/sw.c`
Purpose: module glue for PCI driver registration, HAL ops wiring, software-variable initialization, firmware request setup, ASPM defaults, and module parameters.

Important symbols/configuration:
- `rtl8723e_init_aspm_vars`: establishes PCIe ASPM policy defaults and backdoor support mode.
- `rtl8723e_init_sw_vars`: initializes DM defaults, RCR/TCR defaults, interrupt masks, power-save options, firmware buffer allocation, firmware filename selection, and async `request_firmware_nowait`.
- `rtl8723e_deinit_sw_vars`: frees firmware buffer.
- `rtl8723e_hal_ops`: central vtable linking this chipset’s hardware/PHY/TRX/LED/BT callbacks into rtlwifi core.
- `rtl8723e_hal_cfg`: chipset descriptor mapping generic rtlwifi indices to RTL8723AE register/constants.
- `rtl8723e_mod_params`: module tunables for software crypto, IPS/LPS, ASPM, MSI, debug, watchdog.
- PCI/module boilerplate: `rtl8723e_pci_ids`, `module_pci_driver`, PM ops.

Dependencies:
- Pulls in virtually every local submodule plus rtlwifi core, BTC coexist, firmware common code.

Integration role:
- This file is the bridge from Linux PCI/module infrastructure into the RTL8723AE-specific implementation.
- `rtl8723e_hal_ops` defines the effective ABI of this driver within rtlwifi.

Risks:
- Firmware selection depends on `rtlhal->version`; if init order changes, wrong blob could be requested.
- `rtl8723e_get_btc_status` always returns `true`, so BT coexist hooks are treated as always present.
- Large `rtl8723e_hal_cfg.maps[]` table is easy to desynchronize from hardware/register definitions.

Study notes:
- Read this first if you want the subsystem topology: it shows which file implements which behavior.
- Module params here explain runtime configuration knobs affecting many code paths elsewhere.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.c`
Purpose: compiled-in hardware initialization tables for MAC, BB PHY, AGC, per-group txpower offsets, and RF path A.

Important symbols/configuration:
- `RTL8723EPHY_REG_1TARRAY`: main BB/PHY register initialization sequence.
- `RTL8723EPHY_REG_ARRAY_PG`: per-power-group/original-offset table used to populate `mcs_txpwrlevel_origoffset`.
- `RTL8723E_RADIOA_1TARRAY`: RF path A script.
- `RTL8723EMAC_ARRAY`: MAC register initialization script.
- `RTL8723EAGCTAB_1TARRAY`: AGC table.

Dependencies:
- Replayed by loaders in `phy.c`/`rf.c`.

Integration role:
- Replaces external firmware/config files for static radio/BB/MAC tuning.
- Acts as ABI-like silicon tuning data tightly coupled to parser logic in `phy.c`.

Risks:
- Opaque magic values with implicit delay sentinels in some arrays.
- Any manual edit is high risk without silicon documentation.
- Pathing is 1T-oriented; code still contains some multi-path branching.

Study notes:
- Treat this as data, not logic. Understanding comes from where each table is consumed.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.h`
Purpose: declarations and lengths for the static initialization tables.

Important symbols/configuration:
- Length macros for PHY, PHY-PG, RADIOA, MAC, and AGC arrays.
- `extern` declarations for arrays defined in `table.c`.

Dependencies:
- Used by `phy.c` and `rf.c`.

Integration role:
- Provides compile-time table size contracts for the replay loops.

Risks:
- Length constants must stay synchronized with `table.c`; there is no automatic bounds check.

Study notes:
- Straightforward reference header.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.c`
Purpose: TX descriptor construction, RX descriptor parsing, PHY-status translation, DMA mapping, and queue polling for RTL8723AE PCI rings.

Important symbols/configuration:
- `_rtl8723e_map_hwqueue_to_fwqueue`: maps beacon/mgmt/control to firmware queue selectors, otherwise uses SKB priority.
- `_rtl8723e_query_rxphystatus` / `translate_rx_signal_stuff`: decode CCK/OFDM PHY status into RSSI, EVM, signal quality/strength, packet-to-self/BSSID matches.
- `rtl8723e_rx_query_desc`: parses RX descriptor fields into `rtl_stats` and `ieee80211_rx_status`, including decrypted/FCS/HT/BW metadata.
- `rtl8723e_tx_fill_desc`: builds normal TX descriptors, including rate, RTS/CTS, BW/subcarrier, AMPDU density, security type, DMA address, MACID/rate-id.
- `rtl8723e_tx_fill_cmddesc`: builds command/H2C transmit descriptors.
- `rtl8723e_set_desc`, `rtl8723e_get_desc`, `rtl8723e_is_tx_desc_closed`, `rtl8723e_tx_polling`: ring/descriptor helpers.

Dependencies:
- Shared descriptor accessor macros and data structures from rtlwifi core and local `trx.h`.
- Power-save state affects HW sequence enabling; LED header is included but not actively used here.

Integration role:
- This is the DMA-facing edge between mac80211 SKBs and hardware rings.
- Its RX PHY parsing feeds rtlwifi signal/statistics machinery.

Risks:
- Descriptor packing is hardware-format-sensitive; small bit mistakes can break TX/RX silently.
- DMA mapping failures only log and return; caller behavior must tolerate unsent packets.
- RX decrypted flag handling has special IEEE80211w correction logic, easy to regress.
- `rtl8723e_is_tx_desc_closed` ignores its `index` argument and checks `ring->idx`, which is worth verifying against caller expectations.

Study notes:
- For transmit flow, start at `rtl8723e_tx_fill_desc`.
- For receive flow, start at `rtl8723e_rx_query_desc`, then follow PHY-status translation.
