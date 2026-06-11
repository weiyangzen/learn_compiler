## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/reg.h`
- Purpose: master RTL8188EE register/bitfield map for MAC, BB, RF, EFUSE/EEPROM, DMA, interrupt, WoL, and power-control programming. This is the chip ABI surface used by almost every other file here.
- Important symbols: register offsets like `REG_*`, RF/BB addresses like `ROFDM*`/`RFPGA*`/`RF_*`, interrupt masks `IMR_*`/`HSIMR_*`, receive config bits `RCR_*`, EEPROM layout constants `EEPROM_*`, and descriptor/power-related masks such as `RFREG_OFFSET_MASK`, `MASKDWORD`, `BW_OPMODE_*`.
- Dependencies/integration: depends on kernel `BIT()` and is consumed directly by `rf.c`, `sw.c`, `trx.c`, and common 8192C code for low-level MMIO/RF/BB access.
- Risks/study notes: the header contains duplicate definitions (`REG_USB_*`, `MAX_MSS_DENSITY_*`, `EEPROM_DEFAULT_LEGACYHTTXPOWERDIFF`), spelling inconsistencies (`REG_BB_ACCEESS_CTRL`), and some macros with trailing semicolons (`_SIFS_CCK_TRX`, `_SIFS_OFDM_TRX`) that are easy to misuse in expressions. Treat it as authoritative but noisy silicon metadata.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.c`
- Purpose: RTL8188EE RF6052 control path for bandwidth switching, CCK/OFDM transmit power programming, and RF-path initialization from headerfile-backed tables.
- Important symbols: `rtl88e_phy_rf6052_set_bandwidth`, `rtl88e_phy_rf6052_set_cck_txpower`, `rtl88e_phy_rf6052_set_ofdm_txpower`, `rtl88e_phy_rf6052_config`, plus helpers that derive power bases and regulatory write values from `rtl_phy` and `rtl_efuse`.
- Dependencies/integration: uses `rtl_set_rfreg`, `rtl_set_bbreg`, `rtl_get_bbreg`, `rtl88e_dm_txpower_track_adjust`, `rtl88e_phy_config_rf_with_headerfile`, and `rtl_priv` substructures. It bridges EEPROM/regulatory state into concrete RF/BB registers during init and channel/power changes.
- Risks/study notes: logic is heavily table/magic-number driven and branches on `eeprom_regulatory`. Power writes are clamped late, not at source. The path-B CCK offset assembly is asymmetric (`<< 24` on byte 15) and worth double-checking. Only paths A/B are materially handled.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.h`
- Purpose: small public interface for the 8188EE RF6052 implementation.
- Important symbols: `RF6052_MAX_TX_PWR` and prototypes for bandwidth, CCK power, OFDM power, and RF config entrypoints.
- Dependencies/integration: included by higher PHY/HAL code that needs to drive RF init or retune operations.
- Risks/study notes: thin header; most semantics live in `rf.c`. The include guard names still reference `RTL92C`, showing reuse from older Realtek families.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/sw.c`
- Purpose: software/HAL bring-up for the PCI driver: default power-management knobs, firmware allocation/request, interrupt masks, HAL op table, PCI IDs, and module parameters.
- Important symbols: `rtl88e_init_sw_vars`, `rtl88e_deinit_sw_vars`, `rtl8188ee_hal_ops`, `rtl88ee_mod_params`, `rtl88ee_hal_cfg`, and `rtl88ee_pci_ids`.
- Dependencies/integration: binds the 8188EE-specific callbacks into generic `rtlwifi` PCI/core infrastructure; maps abstract HAL register IDs to `reg.h` constants; requests `rtlwifi/rtl8188efw.bin`.
- Risks/study notes: several behaviors are hard-coded here, especially ASPM defaults and IRQ masks. `get_btc_status()` always returns `false`, so BT coexist status is effectively stubbed. The module-parameter description says `fwlps` default is `1`, but `rtl88ee_mod_params.fwctrl_lps` is initialized to `false`, which is a visible documentation/config drift.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/table.c`
- Purpose: compiled-in hardware programming tables for PHY, per-page power-group data, radio A, MAC, and AGC initialization.
- Important symbols: `RTL8188EEPHY_REG_1TARRAY`, `RTL8188EEPHY_REG_ARRAY_PG`, `RTL8188EE_RADIOA_1TARRAY`, `RTL8188EEMAC_1T_ARRAY`, `RTL8188EEAGCTAB_1TARRAY`.
- Dependencies/integration: consumed by init/config code via headerfile-driven loaders; the data format is positional: mostly register/value pairs, except `*_PG` which uses register/mask/value triples.
- Risks/study notes: this is opaque firmware-like tuning data, not self-describing code. Consumers must know the stride and interpretation exactly. Any mismatch between loader expectations and declared array lengths will silently corrupt init sequences.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/table.h`
- Purpose: exports the hardware table arrays and their lengths.
- Important symbols: `RTL8188EEPHY_REG_1TARRAYLEN`, `RTL8188EEPHY_REG_ARRAY_PGLEN`, `RTL8188EE_RADIOA_1TARRAYLEN`, `RTL8188EEMAC_1T_ARRAYLEN`, `RTL8188EEAGCTAB_1TARRAYLEN`.
- Dependencies/integration: used by PHY/RF loaders to walk the static arrays in `table.c`.
- Risks/study notes: lengths are counts of `u32` elements, not bytes or logical entries; callers must divide appropriately for pair/triple formats.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.c`
- Purpose: PCI TX/RX datapath glue: hardware queue mapping, RX descriptor parsing and PHY status translation, TX descriptor filling, command descriptor creation, descriptor accessor helpers, and TX polling.
- Important symbols: `_rtl88ee_query_rxphystatus`, `_rtl88ee_translate_rx_signal_stuff`, `rtl88ee_rx_query_desc`, `rtl88ee_tx_fill_desc`, `rtl88ee_tx_fill_cmddesc`, `rtl88ee_set_desc`, `rtl88ee_get_desc`, `rtl88ee_tx_polling`.
- Dependencies/integration: sits between mac80211 SKBs/`ieee80211_rx_status` and the 8188EE descriptor ABI from `trx.h`; calls into DM/antenna/PHY helpers and uses many `reg.h` constants and `rtl_priv` structures.
- Risks/study notes: RX signal computations use many empirical offsets and per-rate branches. `rtl88ee_is_tx_desc_closed()` ignores its `index` argument and inspects `ring->idx`, which is suspicious if callers expect arbitrary-slot checks. DMA addresses are written as 32-bit values via descriptor helpers, so high-address handling depends on broader PCI setup not shown here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.h`
- Purpose: formal descriptor ABI definition for RTL8188EE TX/RX rings, plus packed PHY-status structs and inline bitfield accessors.
- Important symbols: sizes (`TX_DESC_SIZE`, `RX_DESC_SIZE`), setter/getter helpers for descriptor words, `struct tx_desc_88e`, `struct rx_desc_88e`, `struct rx_fwinfo_88e`, `struct phy_status_rpt`, and `RTL8188_RX_HAL_IS_CCK_RATE`.
- Dependencies/integration: used directly by `trx.c` and any ring-management code; relies on kernel helpers like `le32p_replace_bits`, `le32_get_bits`, `GENMASK`, `BIT`.
- Risks/study notes: this file is the binary contract with hardware. Bitfield ordering in packed structs is endian-sensitive and the code already special-cases one bitfield block. The “USB” naming in `USB_HWDESC_HEADER_LEN` is misleading in a PCI driver but functionally used as a generic descriptor header size.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/Makefile`
- Purpose: builds the shared `rtl8192c-common` object from `main.o`, `dm_common.o`, `fw_common.o`, and `phy_common.o`.
- Important symbols/configuration: `obj-$(CONFIG_RTL8192C_COMMON)` and the common object member list.
- Dependencies/integration: this common library is reused by chip-family drivers like 8188EE through shared headers/functions.
- Risks/study notes: very small, but it establishes that the 8192C directory is a shared support layer rather than a standalone driver.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.c`
- Purpose: shared dynamic-management engine: DIG/false-alarm control, EDCA turbo, dynamic TX power, thermal tracking, RF saving, BT coexistence policy, and watchdog orchestration.
- Important symbols: swing tables (`ofdmswing_table`, `cckswing_table_*`), `rtl92c_dm_watchdog`, `rtl92c_dm_write_dig`, `rtl92c_dm_dynamic_txpower`, `rtl92c_dm_check_txpower_tracking`, `rtl92c_dm_bt_coexist`, and helper routines for false-alarm stats and power tracking.
- Dependencies/integration: depends on shared PHY helpers (`rtl92c_phy_*`), low-level BB/RF access, `rtl_priv` DM/BT/PS state, and `reg.h` register definitions from the 8192CE family. This is a periodic control loop used by higher HAL code.
- Risks/study notes: many thresholds are magic constants derived from vendor tuning. Several functions use `static` locals (`initialized`, `last_txok_cnt`, `media_connect`) that are shared across devices, which is risky in multi-device scenarios. `txpwr_level[]` in the thermal callback is declared but never populated before influencing compensation branches, so that path deserves scrutiny.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.h`
- Purpose: declarations and constants for the shared DM subsystem.
- Important symbols: DIG thresholds, TX power levels (`TXHIGHPWRLEVEL_*`), feature flags (`DYNAMIC_FUNC_*`), RSSI selectors, and exported APIs like `rtl92c_dm_watchdog`, `rtl92c_dm_dynamic_txpower`, and BT coexistence helpers.
- Dependencies/integration: includes `wifi.h`, `rtl8192ce/def.h`, `rtl8192ce/reg.h`, and `fw_common.h`, showing that “common” DM code is still anchored to the 8192C/8192CE register model.
- Risks/study notes: compile-time constants here directly shape runtime behavior in `dm_common.c`; tuning changes are global across all users of this common layer.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.c`
- Purpose: shared firmware transport layer: enable/disable download mode, page/block firmware writes, ready polling, H2C mailbox commands, firmware self-reset, reserved-page packet programming, and P2P power-save offload setup.
- Important symbols: `rtl92c_download_fw`, `rtl92c_fill_h2c_cmd`, `rtl92c_firmware_selfreset`, `rtl92c_set_fw_pwrmode_cmd`, `rtl92c_set_fw_rsvdpagepkt`, `rtl92c_set_fw_joinbss_report_cmd`, `rtl92c_set_p2p_ps_offload_cmd`.
- Dependencies/integration: uses common PCI/core/efuse helpers plus 8192CE `reg.h`/`def.h`. This is the shared control-plane bridge between host driver state and onboard MCU firmware.
- Risks/study notes: `_rtl92c_fill_h2c_command()` serializes mailbox access with a spinlock plus busy-wait loops; failures mostly log and break rather than propagating rich errors. `rtl92c_download_fw()` logs when `_rtl92c_fw_free_to_go()` fails but still returns `0`, which can hide firmware-start failures from callers. Reserved-page contents are hard-coded byte templates patched in place.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.h`
- Purpose: firmware/H2C constants, version macros, packet-location setters, and public declarations for the shared firmware helpers.
- Important symbols: firmware sizing/polling constants, chip-version classifiers (`IS_NORMAL_CHIP`, `IS_92C_SERIAL`, `IS_81XXC_VENDOR_UMC_B_CUT`), `pagenum_128`, and `SET_H2CCMD_*` macros.
- Dependencies/integration: included by DM/common HAL code that needs firmware download or command submission.
- Risks/study notes: most command “setters” are raw byte writes with no validation, so callers must provide exact lengths and layouts. Version macros encode family knowledge compactly but make control flow harder to audit.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/main.c`
- Purpose: module metadata stub for the shared `rtl8192c-common` object.
- Important symbols: only `MODULE_AUTHOR`, `MODULE_LICENSE`, and `MODULE_DESCRIPTION`.
- Dependencies/integration: paired with the `Makefile` so the common support code builds as a kernel module component with proper metadata.
- Risks/study notes: no runtime logic here; it only brands the shared support module.
