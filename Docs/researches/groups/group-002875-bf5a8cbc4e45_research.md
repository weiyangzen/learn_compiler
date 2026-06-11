## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.h`
- Purpose: declarative power-sequence script header for RTL8723BE/8723B state transitions. It defines step counts plus macro-expanded `struct wlan_pwr_cfg` command lists for `CARDEMU`, `ACT`, `LPS`, `SUS`, `PDN`, and card-disable flows.
- Important symbols/config: `RTL8723B_TRANS_*_STEPS`, command macros like `RTL8723B_TRANS_CARDEMU_TO_ACT`, and exported flow arrays such as `rtl8723B_power_on_flow`, `rtl8723B_suspend_flow`, `rtl8723B_enter_lps_flow`. Commands use `PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_CMD_DELAY`, interface masks, and base-address selectors from `../pwrseqcmd.h`.
- Dependencies/integration: consumed by power-management code that materializes these macro lists into the extern flow arrays and runs them against MAC/SDIO/PCIe registers. Register offsets here match names later defined in `reg.h`.
- Risks/study notes: this file mixes PCIe, USB, and SDIO conditionals in one script set; mistakes in interface masks are hard to audit. There is also visible naming/shape drift: `CARDEMU_TO_CARDDIS` and `CARDDIS_TO_CARDEMU` macros exist, but extern flow sizes for enable/disable use `*_ACT_TO_CARDEMU` and `*_CARDEMU_TO_PDN` counts, so the eventual array composition should be checked in the implementation file.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/reg.h`
- Purpose: master RTL8723BE register/bitfield dictionary spanning MAC, PCIe, USB, EFUSE, security CAM, PHY/BB/RF, DMA, rate tables, interrupt masks, EEPROM layout, and calibration registers.
- Important symbols/config: register addresses like `REG_SYS_FUNC_EN`, `REG_MCUFWDL`, `REG_PCIE_CTRL_REG`; interrupt bits `IMR_*`/`HSIMR_*`; receive-control bits `RCR_*`; RF/BB addresses like `RFPGA0_*`, `ROFDM0_*`, `RF_CHNLBW`; EEPROM offsets/defaults such as `EEPROM_MAC_ADDR`, `EEPROM_CHANNELPLAN`, `EEPROM_DEFAULT_*`.
- Dependencies/integration: this header underpins nearly every visible RTL8723BE file: `sw.c` uses interrupt/RCR/EFUSE constants, `rf.c` uses RF and TXAGC registers, `trx.c` uses polling and queue-control registers, and `rtl8723com/fw_common.c` uses firmware-download registers.
- Risks/study notes: it is large, copy-heavy, and contains duplicate definitions (`REG_USB_*`, `MAX_MSS_DENSITY_*`, status bits) plus mixed 8723/88E naming, so edits must avoid silent redefinition drift. Treat it as ABI surface for MMIO access: incorrect masks here corrupt hardware state globally.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.c`
- Purpose: RTL8723BE RF6052 control logic for bandwidth switching, CCK/OFDM transmit-power programming, regulatory power shaping, and RF path initialization from parameter tables/header files.
- Important symbols/config: `rtl8723be_phy_rf6052_set_bandwidth`, `rtl8723be_phy_rf6052_set_cck_txpower`, `rtl8723be_phy_rf6052_set_ofdm_txpower`, `_rtl8723be_get_txpower_writeval_by_regulatory`, `_rtl8723be_write_ofdm_power_reg`, `rtl8723be_phy_rf6052_config`. It relies on `RF6052_MAX_TX_PWR`, `rtlphy->mcs_txpwrlevel_origoffset`, EFUSE regulatory mode, and dynamic-TX-power state from `dm`.
- Dependencies/integration: uses common register accessors (`rtl_set_bbreg`, `rtl_set_rfreg`, `rtl_get_bbreg`) and RF definitions from `reg.h`; integrates with DM power tracking via `rtl8723be_dm_txpower_track_adjust`; final RF programming depends on headerfile/table-based config via `rtl8723be_phy_config_rf_with_headerfile`.
- Risks/study notes: power values are byte-packed arithmetic on `u32`s, so saturation behavior is subtle. OFDM writes are clamped after final composition, but CCK tracking adjustment occurs after initial clamping and is written without a second explicit saturation pass. The code also only actively configures RF paths A/B; C/D cases are stubbed out.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.h`
- Purpose: public RF6052 interface for the RTL8723BE subdriver.
- Important symbols/config: `RF6052_MAX_TX_PWR` and prototypes for bandwidth, CCK/OFDM TX-power, and RF configuration entry points.
- Dependencies/integration: included by PHY/HW code that needs to drive RF programming; the implementation lives in `rf.c`.
- Risks/study notes: minimal surface, but it defines the cap used by per-byte TX-power clipping, so any change affects regulatory and thermal behavior across CCK and OFDM paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/sw.c`
- Purpose: PCI driver/software glue for RTL8723BE. It initializes software defaults, firmware loading, ASPM/LPS policy, HAL ops, module parameters, PCI IDs, and module registration.
- Important symbols/config: `rtl8723be_init_sw_vars`, `rtl8723be_deinit_sw_vars`, `rtl8723be_hal_ops`, `rtl8723be_hal_cfg`, `rtl8723be_mod_params`, `rtl8723be_pci_ids`. Notable defaults: firmware buffer `0x8000`, default firmware `"rtlwifi/rtl8723befw_36.bin"`, alt firmware `"rtlwifi/rtl8723befw.bin"`, `aspm_support=1`, `fwctrl_lps=true`.
- Dependencies/integration: wires this chip into the generic rtlwifi PCI framework via `rtl_pci_probe`/`rtl_pci_disconnect`, maps generic HAL register indices to `reg.h` values, and points common callbacks at `rtl8723com` helpers and local TX/RX/PHY/HW functions.
- Risks/study notes: `rtl8723be_get_btc_status()` is a stub that always returns `true`, so coexistence readiness is not actually probed here. Firmware load is asynchronous via `request_firmware_nowait`; error returns are plain `1`, not detailed errno values, which reduces diagnosability.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.c`
- Purpose: compiled-in hardware init tables for RTL8723BE baseband, MAC, AGC, and radio configuration.
- Important symbols/config: arrays `RTL8723BEPHY_REG_1TARRAY`, `RTL8723BEPHY_REG_ARRAY_PG`, `RTL8723BE_RADIOA_1TARRAY`, `RTL8723BEMAC_1T_ARRAY`, `RTL8723BEAGCTAB_1TARRAY` and their `*_LEN` exports. These are address/value streams, with some sentinel-looking control words such as `0x80002000`, `0x90003000`, `0xA0000000`.
- Dependencies/integration: consumed by PHY/RF initialization code, likely through helper parsers referenced from `rf.c` and local PHY code not shown. `table.h` exposes them.
- Risks/study notes: contents are opaque magic constants tied to chip bring-up and calibration. The non-register control words imply a custom interpreter format; readers should locate that parser before modifying any sequence.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.h`
- Purpose: extern declarations for the RTL8723BE init tables defined in `table.c`.
- Important symbols/config: exported array names and lengths for PHY, page-group, radio, MAC, and AGC tables.
- Dependencies/integration: included by code that loads hardware parameter tables during init/calibration.
- Risks/study notes: trivial header, but the pairing between `*_ARRAY` and `*_ARRAYLEN` is part of the table ABI; mismatches would break parsers without compile-time detection.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.c`
- Purpose: transmit/receive descriptor handling plus RX PHY-status translation for RTL8723BE PCI traffic.
- Important symbols/config: `_rtl8723be_map_hwqueue_to_fwqueue`, `rtl8723be_rx_query_desc`, `rtl8723be_tx_fill_desc`, `rtl8723be_tx_fill_cmddesc`, `rtl8723be_set_desc`, `rtl8723be_get_desc`, `rtl8723be_is_tx_desc_closed`, `rtl8723be_tx_polling`. RX path decodes `rx_fwinfo_8723be`/`phy_status_rpt`; TX path programs rate, BW, aggregation, RTS/CTS, security type, DMA address, and optional early-mode metadata.
- Dependencies/integration: heavily depends on descriptor accessors in `trx.h`, register constants from `reg.h`, mac80211 headers/status structs, PCI DMA mapping, and rtlwifi helper APIs such as `rtl_process_phyinfo`, `rtl_set_tx_report`, `rtl_get_tcb_desc`.
- Risks/study notes: `rtl8723be_is_tx_desc_closed()` ignores its `index` parameter and instead inspects `ring->idx`, so callers expecting per-index checks should be reviewed. RX AMPDU parsing also sets both `isampdu` and `isfirst_ampdu` from `paggr`; the packed descriptor struct contains a separate `faggr` bit, so first-subframe fidelity is not used here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.h`
- Purpose: descriptor ABI header for RTL8723BE, containing bitfield accessors, descriptor sizes, early-mode helpers, RX PHY structs, and packed TX/RX descriptor layouts.
- Important symbols/config: `TX_DESC_SIZE`, `RX_DESC_SIZE`, `USB_HWDESC_HEADER_LEN`, the `set_tx_desc_*` / `get_rx_desc_*` inline helpers, `phy_status_rpt`, `rx_fwinfo_8723be`, `tx_desc_8723be`, `rx_desc_8723be`.
- Dependencies/integration: used directly by `trx.c`; accessors rely on kernel bit helpers `le32p_replace_bits` and `le32_get_bits`. The packed structs document the intended descriptor layout but the code mostly uses manual bit extraction helpers instead of field access.
- Risks/study notes: helper definitions are the true executable ABI, and they do not always visually mirror the packed bitfield structs. For example, `get_rx_desc_rxmcs()` reads bits `6:0` while the struct describes `rxmcs:6` plus a separate `rxht` bit; this deserves care when auditing rate decoding.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/Makefile`
- Purpose: build recipe for the shared `rtl8723-common` helper module.
- Important symbols/config: `rtl8723-common-objs := main.o dm_common.o fw_common.o phy_common.o` and `obj-$(CONFIG_RTL8723_COMMON) += rtl8723-common.o`.
- Dependencies/integration: packages the shared firmware, PHY, and DM helpers consumed by both RTL8723AE and RTL8723BE code.
- Risks/study notes: small but important linkage boundary; moving functions between chip-local and common code changes symbol-export expectations.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.c`
- Purpose: shared dynamic-management initialization for 8723AE/8723BE.
- Important symbols/config: `rtl8723_dm_init_dynamic_txpower`, `rtl8723_dm_init_edca_turbo`, `rtl8723_dm_init_dynamic_bb_powersaving`. They reset `dynamic_txhighpower_lvl`, EDCA turbo flags, and BB power-save state in `rtl_priv->dm` / `dm_pstable`.
- Dependencies/integration: exported GPL symbols for chip-specific DM code; includes `../rtl8723ae/dm.h` for shared enums like `TXHIGHPWRLEVEL_*`, `CCA_MAX`, `RF_MAX`.
- Risks/study notes: this file only initializes state, it does not enforce policy. Call-order matters because later TX-power code in `rf.c` reads these fields.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.h`
- Purpose: prototypes for the shared DM init helpers.
- Important symbols/config: declarations for dynamic TX power, EDCA turbo, and BB power-saving init routines.
- Dependencies/integration: included by chip-local DM/HW init code.
- Risks/study notes: thin header; its main value is marking which DM setup is intentionally shared across 8723 variants.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.c`
- Purpose: shared firmware download/reset flow for RTL8723-family devices.
- Important symbols/config: `rtl8723_enable_fw_download`, `rtl8723_write_fw`, `rtl8723ae_firmware_selfreset`, `rtl8723be_firmware_selfreset`, `rtl8723_fw_free_to_go`, `rtl8723_download_fw`. Key protocol bits are `MCUFWDL_RDY`, `FWDL_CHKSUM_RPT`, `WINTINI_RDY`, page size `4096`, and per-chip max-page selection (`6` for AE, `8` for BE).
- Dependencies/integration: uses register constants from `fw_common.h` and lower-level helpers like `rtl_fw_page_write`, `rtl_fill_dummy`, `rtl_read/write_*`; called from chip init after firmware has been fetched in `sw.c`.
- Risks/study notes: `rtl8723_download_fw()` logs an error if `rtl8723_fw_free_to_go()` fails but still returns `0`, which can mask firmware bring-up failures. The `version` parameter passed into `rtl8723_write_fw()` is unused in the visible implementation.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.h`
- Purpose: shared firmware-download constants, command IDs, version enums, and function prototypes for RTL8723-family code.
- Important symbols/config: register addresses `REG_SYS_FUNC_EN`, `REG_MCUFWDL`, `REG_RSV_CTRL`, `REG_HMETFR`; timeouts `FW_8723A_POLLING_TIMEOUT_COUNT`, `FW_8723B_POLLING_TIMEOUT_COUNT`; enum `version_8723e`; H2C command enum `rtl8723be_cmd`.
- Dependencies/integration: consumed by `fw_common.c` and chip-local firmware/H2C code.
- Risks/study notes: the H2C enum is RTL8723BE-specific despite living in common code, so shared users must avoid assuming uniform command semantics across 8723 variants.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/main.c`
- Purpose: module metadata container for the shared `rtl8723-common` component.
- Important symbols/config: only `MODULE_AUTHOR`, `MODULE_LICENSE`, and `MODULE_DESCRIPTION`.
- Dependencies/integration: built into `rtl8723-common.o` by the common Makefile.
- Risks/study notes: no code path impact; purely packaging/attribution.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.c`
- Purpose: shared BB/RF register access, RF serial I/O, calibration helpers, IQK matrix application, and RF-path register-definition setup for RTL8723-family devices.
- Important symbols/config: `rtl8723_phy_query_bb_reg`, `rtl8723_phy_set_bb_reg`, `rtl8723_phy_rf_serial_read/write`, `rtl8723_phy_init_bb_rf_reg_def`, `rtl8723_phy_set_sw_chnl_cmdarray`, IQK helpers like `rtl8723_phy_path_a_fill_iqk_matrix`, `rtl8723_phy_path_adda_on`, `rtl8723_phy_pi_mode_switch`.
- Dependencies/integration: exported GPL symbols used by chip-local PHY/RF code. It binds abstract `rtl_phy->phyreg_def[]` fields to concrete BB/RF register addresses from `../rtl8723ae/reg.h`, which is notable because the common layer is using AE register naming for shared hardware blocks.
- Risks/study notes: `RT_CANNOT_IO(hw)` is defined as `false` in the header, so the visible I/O guards are placeholders rather than real protection. Many helpers manipulate calibration state through hard-coded register addresses and masks; changes require chip-sequence awareness, not just C-level reasoning.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.h`
- Purpose: public interface for shared 8723 PHY helpers and software-channel command building.
- Important symbols/config: `enum swchnlcmd_id`, `struct swchnlcmd`, prototypes for BB/RF access, channel-command assembly, IQK, ADDA/MAC save-restore, and PI-mode control. `RT_CANNOT_IO(hw)` is defined here as `false`.
- Dependencies/integration: included by chip-local PHY/RF code and common firmware/calibration paths.
- Risks/study notes: because `RT_CANNOT_IO` is a compile-time false macro, callers get no runtime I/O gating from this layer. The command enum includes a typo-like `CMDID_SET_TXPOWEROWER_LEVEL`, worth recognizing when tracing generated channel-switch tables.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/Makefile`
- Purpose: sibling driver build recipe for `rtl8821ae`.
- Important symbols/config: object list includes `dm.o`, `fw.o`, `hw.o`, `led.o`, `phy.o`, `pwrseq.o`, `rf.o`, `sw.o`, `table.o`, `trx.o`; target is `obj-$(CONFIG_RTL8821AE) += rtl8821ae.o`.
- Dependencies/integration: included in this subset as nearby rtlwifi build context; it shows the standard Realtek subdriver composition mirrored by `rtl8723be`.
- Risks/study notes: no direct RTL8723BE behavior here, but useful as a structural comparison point when locating missing chip-local files.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/def.h`
- Purpose: capability/rate/chip-definition header for the separate RTL8821AE/RTL8812AE driver family.
- Important symbols/config: rate codes `MGN_*`, chip-version parsing macros, board/RF/power enums, queue-select enum `rtl_desc_qsel`, and `struct h2c_cmd_8821ae`. It also defines VHT data subchannel enums and chip-ID masks.
- Dependencies/integration: not directly referenced by the visible RTL8723BE files, but it shows the broader rtlwifi convention for rate IDs, queue selectors, chip-version decoding, and H2C command packaging.
- Risks/study notes: this is a sibling-family header, so shared-looking names should not be assumed binary-compatible with RTL8723BE. Its presence is mainly useful for comparative study, not direct integration with the 8723BE path shown above.
