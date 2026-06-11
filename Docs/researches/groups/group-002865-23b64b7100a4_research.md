## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.c`
- Purpose: shared RTL8192C PHY/RF support used by chip-specific drivers, covering BB/RF register access, TX power computation, channel/bandwidth switching, IQ/LC/AP calibration entry points, RF path switching, scan-time IO state changes, and RF sleep/on helpers.
- Important symbols: `rtl92c_phy_query_bb_reg`/`rtl92c_phy_set_bb_reg` implement masked BB read/write; `_rtl92c_phy_rf_serial_read`/`_rtl92c_phy_rf_serial_write` drive 3-wire RF access; `_rtl92c_phy_bb8192c_config_parafile` loads PHY/AGC tables through cfg ops; `rtl92c_phy_set_txpower_level`, `rtl92c_phy_update_txpower_dbm`, `_rtl92c_phy_{dbm_to_txpwr_idx,txpwr_idx_to_dbm}` manage channel power state; `rtl92c_phy_set_bw_mode`, `rtl92c_phy_sw_chnl`, `_rtl92c_phy_sw_chnl_step_by_step` coordinate bandwidth/channel changes; `rtl92c_phy_iq_calibrate` is the large IQK orchestration entry.
- Dependencies: heavily depends on `struct rtl_priv/rtl_phy/rtl_efuse/rtl_hal`, chip cfg ops (`phy_rf6052_config`, `config_bb_with_headerfile`, `phy_set_bw_mode_callback`, `phy_lc_calibrate`), register constants from `reg.h`, and generic helpers/macros such as `rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_set_rfreg`, `calculate_bit_shift`, `IS_92C_SERIAL`.
- Integration role: this is the reusable “common PHY layer” that rtl8192ce wires into its `rtl_hal_ops`; many functions are `EXPORT_SYMBOL`, so other rtlwifi 8192c-family modules can reuse them.
- Risks: deprecated firmware RF accessors always warn and return no data; `RT_CANNOT_IO(hw)` is compiled as `false` in headers, so “cannot IO” guards are effectively dead in this subset; `rtl8192_phy_check_is_legal_rfpath()` always returns true; AP calibration body is empty; IQK/channel-switch code is timing- and register-sequence-sensitive and packed with magic addresses.
- Study notes: follow call flow from chip init in `rtl8192ce/hw.c` into `rtl92c_phy_{mac,bb,rf}_config`, then into power/channel functions; the `phyreg_def[]` initialization is key for understanding RF path abstraction.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.h`
- Purpose: shared declarations/constants for the RTL8192C PHY common layer.
- Important symbols/configuration: command-table sizes (`MAX_PRECMD_CNT`, `MAX_RFDEPENDCMD_CNT`, `MAX_POSTCMD_CNT`), calibration limits (`IQK_*`, `MAX_TOLERANCE`, `MAX_TXPWR_IDX_NMODE_92S`), EEPROM content offsets (`CT_OFFSET_*`), `enum swchnlcmd_id`, `struct swchnlcmd`, `enum baseband_config_type`, `struct tx_power_struct`, and exported PHY function prototypes.
- Dependencies: types from mac80211/kernel and driver-wide enums like `enum radio_path`, `enum rf_pwrstate`, `enum io_type`, `enum wireless_mode`.
- Integration role: establishes the common API contract used by rtl8192ce `phy.c`, `rf.c`, `hw.c`, and potentially sibling 8192c-family drivers.
- Risks: contains misspelled prototype names such as `rtl92c_phy_config_rf_with_feaderfile`; duplicates many constants later repeated in `rtl8192ce/phy.h`; `RT_CANNOT_IO(hw)` hardcodes `false`, masking error-path behavior in this subset.
- Study notes: compare with `rtl8192ce/phy.h` to see which pieces are intended shared-vs-chip-local and where declarations diverged over time.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/Makefile`
- Purpose: builds the `rtl8192ce` PCI driver module from the listed object files.
- Important configuration: `rtl8192ce-objs := dm.o hw.o led.o phy.o rf.o sw.o table.o trx.o`; `obj-$(CONFIG_RTL8192CE) += rtl8192ce.o`.
- Dependencies: Kbuild selects this module only when `CONFIG_RTL8192CE` is enabled; `trx.o` is required although not shown in this work item.
- Integration role: defines the compilation boundary for the chip-specific PCI implementation layered atop shared rtlwifi code.
- Risks: object list implies runtime-critical code exists outside this subset (`trx.o`), so RX/TX descriptor behavior cannot be fully understood from these notes alone.
- Study notes: use this as the map of chip-specific compilation units before diving into cross-file call paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/def.h`
- Purpose: chip-family definitions for version IDs, RF/power-state enums, queue selectors, and small support structs.
- Important symbols: `enum version_8192c` encodes silicon/vendor/cut variants; `enum rf_optype`, `enum rf_power_state`, and `enum rtl_desc_qsel` are used across PHY/HW code; macros like `CHIP_BONDING_IDENTIFIER`, `RF_TYPE_1T2R`, `CHIP_VER_B` feed chip-version decoding.
- Dependencies: generic kernel `BIT()` and driver-wide types/macros from included headers.
- Integration role: provides the semantic enums/macros used by init, version detection, power management, queue selection, and RF mode selection.
- Risks: version naming has typos (`VERSION_NORMA_UMC...`), and “enum rf_power_state” names (`RF_ON`, etc.) differ from later runtime state names (`ERFON`, `ERFOFF`) used elsewhere, increasing cognitive overhead.
- Study notes: read alongside `_rtl92ce_read_chip_version()` in `hw.c` to see how raw register bits map to RF topology and cut-specific behavior.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.c`
- Purpose: rtl8192ce dynamic-mechanism logic in this subset is limited to dynamic TX power selection.
- Important symbols: `rtl92ce_dm_dynamic_txpower()` computes `dynamic_txhighpower_lvl` from link state and undecorated signal power (`undec_sm_pwdb` / `entry_min_undec_sm_pwdb`) using thresholds from `dm.h`, and triggers `rtl92c_phy_set_txpower_level()` when the level changes.
- Dependencies: `rtl_priv->dm`, `rtl_mac->link_state/opmode`, and common PHY power programming.
- Integration role: chip-specific hook exposed through `rtl_hal_ops.dm_dynamic_txpower`; feeds scan/BT/regulatory-aware TX power programming in `rf.c`.
- Risks: only three effective states are used here despite five symbolic levels; comments/log strings still reference older 8192S naming; behavior depends on external maintenance of RSSI metrics not visible in this subset.
- Study notes: pair with `_rtl92c_get_txpower_writeval_by_regulatory()` in `rf.c`, which consumes `dynamic_txhighpower_lvl`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.h`
- Purpose: declarations and thresholds for dynamic management features.
- Important symbols/configuration: disable flags (`HAL_DM_DIG_DISABLE`, `HAL_DM_HIPWR_DISABLE`), RSSI/false-alarm thresholds, dynamic TX power levels (`TXHIGHPWRLEVEL_*`), near-field thresholds (`TX_POWER_NEAR_FIELD_THRESH_LVL2/LVL1`), and function prototypes for common/chip-specific DM hooks.
- Dependencies: shared DM code outside this subset provides most declared functions.
- Integration role: central constants for runtime tuning decisions in `dm.c`, `hw.c`, and shared DM code.
- Risks: many declarations are not implemented in this subset, so this header spans broader rtl8192c DM behavior than can be inspected here.
- Study notes: the TX power threshold constants are the only ones directly exercised in visible code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/hw.c`
- Purpose: chip-specific hardware control plane: MAC init, register programming, EEPROM/EFUSE parsing, beacon/interrupt/QoS configuration, security CAM programming, BT coexist init, rate-table/rate-mask programming, and top-level device init/shutdown.
- Important symbols: `rtl92ce_hw_init()` is the main bring-up sequence; `_rtl92ce_init_mac()` programs LLT, DMA rings, clocks, and core MAC registers; `_rtl92ce_read_chip_version()` decodes silicon type and sets `rtlphy->rf_type`; `_rtl92ce_read_txpower_info_from_hwpg()` expands EEPROM/EFUSE power data into per-channel arrays; `rtl92ce_set_hw_reg()`/`rtl92ce_get_hw_reg()` implement the hardware-variable dispatch surface used by generic rtlwifi; `rtl92ce_set_key()` manages CAM entries.
- Dependencies: deep use of shared rtlwifi subsystems (`efuse`, `cam`, `ps`, `fw_common`, `phy_common`, DM, LED, PCI rings), register macros from `reg.h`, and chip cfg ops.
- Integration role: this is the rtl8192ce-specific backbone behind `rtl_hal_ops`: it binds mac80211-facing operations to MMIO programming, firmware commands, EEPROM-derived policy, and PHY calibration.
- Risks: many operations rely on raw magic register sequences and timing; init temporarily reenables IRQs manually; several code paths branch on chip cut/vendor and BT coexist flags; `rtl92ce_set_hw_reg()` is a very large dispatcher with mixed policy/hardware programming, making regressions hard to localize.
- Study notes: the best entry points are `rtl92ce_hw_init()`, `_rtl92ce_read_adapter_info()`, and `rtl92ce_set_hw_reg()`; then trace into common PHY and RF helpers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/hw.h`
- Purpose: rtl8192ce hardware-layer declarations plus the channel-group helper.
- Important symbols: `rtl92c_get_chnl_group()` maps channel numbers into 3 EEPROM power groups; function prototypes expose init, EEPROM read, interrupt control, QoS/beacon programming, rate-table updates, radio GPIO checking, security, and BT coexist helpers.
- Dependencies: shared driver structs and enums from rtlwifi/mac80211.
- Integration role: external interface for `hw.c`, used from `sw.c` and other chip-specific modules.
- Risks: header is API-only; actual semantics depend on large stateful implementations in `hw.c`.
- Study notes: `rtl92c_get_chnl_group()` is important because it feeds EEPROM power-table expansion in `hw.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/led.c`
- Purpose: simple LED GPIO/MMIO control for rtl8192ce.
- Important symbols: `rtl92ce_sw_led_on()` and `rtl92ce_sw_led_off()` manipulate `REG_LEDCFG2`; `rtl92ce_led_control()` filters actions during RF-off states and routes to `_rtl92ce_sw_led_control()`.
- Dependencies: `rtl_priv->ledctl` for LED pin selection and open-drain behavior, and `rtl_ps_ctl` for RF-off reason gating.
- Integration role: registered as `led_control` in `rtl_hal_ops`; used by init, link-state changes, and RF power state changes.
- Risks: only a subset of `enum led_ctl_mode` is acted on; invalid pins/actions mostly log and continue; behavior is tightly register-layout-specific.
- Study notes: LED0 is the main path; LED1/GPI00 are minimally handled.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/led.h`
- Purpose: LED control function declarations.
- Important symbols: prototypes for `rtl92ce_sw_led_on`, `rtl92ce_sw_led_off`, `rtl92ce_led_control`.
- Dependencies: driver-wide LED enums and `struct ieee80211_hw`.
- Integration role: narrow API surface consumed by `hw.c` and `sw.c`.
- Risks: none beyond being a thin declaration header.
- Study notes: implementation complexity lives entirely in `led.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.c`
- Purpose: rtl8192ce PHY-layer glue between common PHY logic and rtl8192ce-specific tables/register programming.
- Important symbols: `rtl92c_phy_query_rf_reg()` and `rtl92ce_phy_set_rf_reg()` wrap RF register access with `rf_lock` and choose 3-wire vs deprecated FW path; `rtl92c_phy_mac_config()` and `rtl92c_phy_bb_config()` drive MAC/BB init; `_rtl92ce_phy_config_bb_with_headerfile()` and `_rtl92ce_phy_config_bb_with_pgheaderfile()` materialize table data from `table.c`; `rtl92c_phy_config_rf_with_headerfile()` loads radio tables; `rtl92ce_phy_set_bw_mode_callback()` applies BB/RF bandwidth changes; `_rtl92ce_phy_lc_calibrate()` handles LC calibration; `_rtl92ce_phy_set_rf_power_state()` implements ERFON/ERFOFF/ERFSLEEP transitions.
- Dependencies: shared common PHY layer (`phy_common.h`), chip tables (`table.h`), RF helpers (`rf.h`), power-save code (`ps.h`), PCI TX rings for sleep drain logic.
- Integration role: chip-specific implementation behind many `rtl_hal_ops` entries, especially BB/RF init and RF power-state transitions.
- Risks: typo drift between declarations (`rtl92ce_phy_bb_config` prototype vs `rtl92c_phy_bb_config` implementation); FW RF path is effectively unusable because common stubs are deprecated; power-state code mixes LED/UI actions, queue draining, and hardware toggles.
- Study notes: this file is the bridge between declarative table data and runtime PHY state; read it together with `table.c` and `phy_common.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.h`
- Purpose: rtl8192ce-local PHY declarations and constants.
- Important symbols/configuration: redefines many common PHY constants (`IQK_*`, `MAX_TOLERANCE`, `MAX_TXPWR_IDX_NMODE_92S`, `RT_CANNOT_IO(hw)`), plus prototypes for rtl8192ce PHY/RF helpers and table-loading functions.
- Dependencies: same shared driver enums/types as `phy_common.h`.
- Integration role: chip-local header used by `hw.c`, `rf.c`, `sw.c`, `dm.c`.
- Risks: strong duplication with `rtl8192c/phy_common.h` invites drift; several prototype names are misspelled or inconsistent (`rtl92c_phy_config_rf_with_feaderfile`, `_rtl92ce_phy_config_mac_with_headerfile` static-vs-prototype mismatch).
- Study notes: treat it as the chip-local facade, but check the common header when something seems duplicated or inconsistent.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/reg.h`
- Purpose: massive register map and bitfield definition header for rtl8192ce/rtl8192c hardware.
- Important symbols/configuration: MMIO register addresses (`REG_*`), PHY/BB register offsets (`RFPGA*`, `ROFDM*`, `RCCK*`, `RTXAGC*`), RF register numbers (`RF_*`), EEPROM offsets/defaults, LLT/DMA/interrupt masks, security CAM constants, power-management bits, rate bitmaps, and numerous field masks used by all other source files.
- Dependencies: none beyond kernel `BIT()` and compile-time inclusion.
- Integration role: this is the hardware ABI description for the entire visible driver subset; every meaningful register access flows through constants here.
- Risks: very large flat namespace with aliases and duplicates (`REG_*`, shorthand names, repeated semantic names), making accidental misuse easy; comments indicate some registers are shared with related chips, so not every define is necessarily rtl8192ce-specific.
- Study notes: keep this open while reading any implementation file; the TX power, bandwidth, and init sequences are unintelligible without it.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.c`
- Purpose: rtl8192ce RF6052-specific configuration and TX power programming.
- Important symbols: `rtl92ce_phy_rf6052_config()` chooses RF path count and loads radio tables; `rtl92ce_phy_rf6052_set_bandwidth()` updates `RF_CHNLBW`; `rtl92ce_phy_rf6052_set_cck_txpower()` and `rtl92ce_phy_rf6052_set_ofdm_txpower()` write BB TXAGC registers; helpers `rtl92c_phy_get_power_base()`, `_rtl92c_get_txpower_writeval_by_regulatory()`, and `_rtl92c_write_ofdm_power_reg()` combine EEPROM power limits, bandwidth, regulatory mode, dynamic-txpower state, and MCS offset tables.
- Dependencies: uses common PHY accessors, `rtl_phy` power-offset tables populated from table/PG data, `rtl_efuse` EEPROM-derived power arrays, and DM dynamic TX power state.
- Integration role: this is the chip RF backend invoked through common PHY code and cfg ops during init, channel change, and scan/link-power updates.
- Risks: heavy reliance on packed 4-byte power fields and magic register groupings; regulatory mode cases materially change the formula path; writes to undocumented addresses `0xc90/0xc98` piggyback on MCS power programming for specific RF types.
- Study notes: understand power programming by following data provenance: EEPROM read in `hw.c` -> PG offsets stored by `_rtl92c_store_pwrindex_diffrate_offset()` -> current channel/bw/regulatory adjustments here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.h`
- Purpose: RF6052-specific declarations and limits.
- Important symbols: `RF6052_MAX_TX_PWR`, `RF6052_MAX_PATH`, and prototypes for RF bandwidth, CCK/OFDM TX power, and RF config functions.
- Dependencies: shared ieee80211/radio-path types.
- Integration role: narrow API used by `phy.c`, `hw.c`, and the common PHY layer via cfg ops.
- Risks: minimal; semantics depend on `rf.c`.
- Study notes: `RF6052_MAX_TX_PWR` is the saturation limit repeatedly enforced in TX power paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/sw.c`
- Purpose: software-side module integration: module init parameters, firmware selection/request, rtlwifi HAL op registration, PCI ID table, and module metadata.
- Important symbols/configuration: `rtl92c_init_sw_vars()` initializes power-save/ASPM defaults, IRQ masks, receive/transmit config, allocates firmware buffer, and requests one of three firmware images based on chip cut; `rtl8192ce_hal_ops` binds chip-specific callbacks; `rtl92ce_hal_cfg` maps rtlwifi abstract registers/flags to hardware constants; `rtl92ce_mod_params` exposes `swenc`, `ips`, `swlps`, `fwlps`, `aspm`, `debug_*`; `rtl92ce_pci_ids` lists supported PCI device IDs.
- Dependencies: generic rtlwifi PCI core (`rtl_pci_probe`, `rtl_pci_disconnect`, suspend/resume ops), chip-specific `hw/phy/rf/dm/led/trx` units, firmware callback `rtl_fw_cb`.
- Integration role: this is the module’s composition root and binary-facing definition: it determines what code is registered with the kernel PCI and firmware subsystems.
- Risks: firmware choice is tightly tied to chip-version detection done earlier; hal-cfg map correctness is critical because the generic rtlwifi core dereferences these indices; many operations depend on functions outside this subset (`trx.o`, core PCI paths).
- Study notes: start here to understand how rtl8192ce plugs into the broader rtlwifi framework and what external entry points the kernel will call.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.c`
- Purpose: compiled-in initialization data tables for MAC, BB, AGC, RF, and power-group configuration.
- Important symbols/configuration: `RTL8192CEPHY_REG_{1T,2T}ARRAY`, `RTL8192CEPHY_REG_ARRAY_PG`, `RTL8192CE_RADIO{A,B}_{1T,2T}ARRAY`, `RTL8192CEMAC_2T_ARRAY`, `RTL8192CEAGCTAB_{1T,2T}ARRAY`; arrays are consumed sequentially as `(addr, value)` or `(addr, mask, value)` tuples.
- Dependencies: consumed by `phy.c` table-loader functions; register meanings come from `reg.h`.
- Integration role: declarative hardware bring-up content embedded into the module binary, replacing external firmware/header scripts for MAC/BB/RF setup.
- Risks: opaque magic data, difficult to review semantically; array ordering is part of the hardware contract; 1T/2T and A/B path variants must stay aligned with chip-version/RF-type detection.
- Study notes: for reverse engineering, group arrays by consumer: MAC table -> `_rtl92c_phy_config_mac_with_headerfile()`, PHY/AGC/PG tables -> BB config, radio tables -> RF config.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.h`
- Purpose: declarations and compile-time lengths for the initialization tables in `table.c`.
- Important symbols: `*_LENGTH` macros and `extern u32 ...[]` declarations for PHY, PG, radio, MAC, and AGC arrays.
- Dependencies: `linux/types.h` for `u32`.
- Integration role: lets `phy.c` select the correct data set at runtime based on RF topology/chip version.
- Risks: table lengths are part of the parser contract in `phy.c`; mismatches would cause silent truncation or overrun.
- Study notes: lengths reveal expected tuple formats indirectly: e.g. PHY/MAC/AGC arrays use even counts, PG array uses triples.
