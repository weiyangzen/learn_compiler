## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.h`
- Purpose: declaration hub for RTL8814A table assets and power-sequence entry points; this header exposes register/programming blobs without defining behavior.
- Important symbols: `rtw8814a_*_tbl` covers MAC/AGC/BB/BB-PG/RF/TX power limit tables, plus per-`typeN` variants for BB PG, TX power limits, and power tracking; `card_disable_flow_8814a[]` and `card_enable_flow_8814a[]` expose power-state scripts.
- Dependencies: requires struct definitions from surrounding `rtw88` core (`struct rtw_table`, `struct rtw_pwr_track_tbl`, `struct rtw_pwr_seq_cmd`), but includes no headers itself.
- Integration role: consumed by the 8814A chip description and bus front-ends so generic `rtw88` code can load chip-specific initialization/calibration data.
- Risks: many type-specific externs imply strong coupling to efuse/RFE selection logic elsewhere; missing or mismatched definitions would fail link-time or silently select wrong calibration paths.
- Study notes: this file is a manifest, not logic; the key follow-up is where `*_typeN_tbl` is selected and how `struct rtw_table` interprets the encoded arrays.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814ae.c`
- Purpose: PCI transport wrapper for RTL8814A.
- Important symbols: `rtw_8814ae_id_table[]` matches Realtek PCI device `0x8813` and stores `&rtw8814a_hw_spec` in `driver_data`; `rtw_8814ae_driver` binds generic PCI callbacks `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, and `rtw_pm_ops`.
- Dependencies: Linux PCI/module APIs plus local `pci.h` and `rtw8814a.h`.
- Integration role: minimal glue layer that hands transport-specific enumeration to the shared `rtw88` PCI core while selecting the 8814A chip descriptor.
- Risks: only one PCI ID is listed in the visible code; unsupported subsystems/devices need table expansion, not logic changes.
- Study notes: there is no chip logic here; the substantive behavior lives in `rtw8814a_hw_spec` and generic PCI helpers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814au.c`
- Purpose: USB transport wrapper for RTL8814A.
- Important symbols: `rtw_8814au_id_table[]` enumerates many OEM VID:PID pairs, all mapped to `&rtw8814a_hw_spec`; `rtw_8814au_driver` uses generic `rtw_usb_probe`/`rtw_usb_disconnect`.
- Dependencies: Linux USB/module APIs plus local `main.h`, `rtw8814a.h`, and `usb.h`.
- Integration role: broad device-ID alias layer for USB dongles using the same 8814A chip implementation.
- Risks: matching uses `USB_DEVICE_AND_INTERFACE_INFO(..., 0xff, 0xff, 0xff)`, so correctness depends on device IDs rather than class filtering; missing OEM IDs are the likely maintenance path.
- Study notes: compare with `rtw8821au.c`; these bus wrappers follow the same pattern and are mostly about ID coverage.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a.c`
- Purpose: core RTL8821A/8811A chip implementation: chip ops, calibration, coexistence hooks, queue/page layout, and the exported `rtw8821a_hw_spec`.
- Important symbols/configuration: `rtw8821a_iqk*()` implements a full IQ calibration flow with MAC/AFE/RF backup/restore, TX/RX result collection, averaging via `rtw88xxa_iqk_finish()`, and different TX paths for `vdf_enable`; `rtw8821a_pwr_track()` toggles thermal-trigger/readback flow and delegates to `rtw88xxa_phy_pwrtrack()`; `rtw8821a_coex_cfg_*()` populates Bluetooth coexistence hooks; `rtw8821a_ops` wires chip callbacks; `page_table_8821a`, `rqpn_table_8821a`, `prioq_addrs_8821a`, `rtw8821a_rfe_defs[]`, and the large coex tables feed `rtw8821a_hw_spec`.
- Dependencies: heavy use of shared `rtw88xxa` helpers, register constants from `reg.h`, PHY/RF accessors, coexistence data structures, and table exports from `rtw8821a_table.h`.
- Integration role: this is the main per-chip policy layer between generic `rtw88` framework code and the static tables/power scripts in `rtw8821a_table.c`; bus-specific modules only point at `rtw8821a_hw_spec`.
- Risks: several hardware-status checks are explicitly overridden (`iqk_ready = true`, `tx_fail = false`) after reading registers, which makes calibration proceed as if hardware succeeded; that may reflect a deliberate typo-fix/workaround, but it also weakens failure detection. Several hooks are stubs (`cfg_ldo25`, `coex_cfg_gnt_fix`, `coex_cfg_gnt_debug`, `coex_cfg_wl_rx_gain`), so feature completeness depends on generic defaults or unused paths. The file is register-magic-heavy and difficult to audit mechanically.
- Study notes: start from `rtw8821a_hw_spec`, then trace into `rtw8821a_ops`; the visible coex tables are explicitly copied from 8821C with one TDMA tweak, so 8821A coexistence behavior here is adapted rather than native.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a.h`
- Purpose: tiny public declaration header for the 8821A chip descriptor.
- Important symbols: `extern const struct rtw_chip_info rtw8821a_hw_spec;`.
- Dependencies: relies on prior inclusion of the definition of `struct rtw_chip_info`.
- Integration role: lets bus drivers and other compilation units reference the shared chip spec without including the full implementation.
- Risks: none in isolation; it is purely an ABI surface for one symbol.
- Study notes: useful as the include boundary between transport glue (`rtw8821au.c`) and chip logic (`rtw8821a.c`).

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a_table.c`
- Purpose: static data store for RTL8821A programming tables, TX power limits, power-state scripts, and thermal power-tracking curves.
- Important symbols/configuration: `rtw8821a_mac`, `rtw8821a_agc`, `rtw8821a_bb`, `rtw8821a_bb_pg`, `rtw8821a_rf_a`, and `rtw8821a_txpwr_lmt` are raw register/value datasets wrapped by `RTW_DECL_TABLE_*` macros into `struct rtw_table` exports; `trans_*_8821a` arrays encode power transitions for card disable/enable/LPS flows; `card_enable_flow_8821a[]`, `enter_lps_flow_8821a[]`, and `card_disable_flow_8821a[]` compose those scripts; `rtw8821a_rtw_pwr_track_tbl` binds multiple 2G/5G positive/negative swing lookup arrays into one thermal-compensation table.
- Dependencies: depends on parser/loader logic hidden behind `RTW_DECL_TABLE_*`, shared power-sequence enums/masks, and core PHY code that interprets BB PG, TX power limit, and power-tracking layouts.
- Integration role: data backend for `rtw8821a_hw_spec`; almost every initialization/calibration path in `rtw8821a.c` reaches into these exported tables.
- Risks: the encoded control words in the AGC/RF tables (`0x8000...`, `0x9000...`, `0xA0000000`, `0xB0000000`) are opaque here and only safe if the loader semantics are understood; editing raw values is high-risk. Power sequences are interface-masked, so subtle USB/PCI/SDIO differences live in data rather than code.
- Study notes: treat this as firmware-like declarative input. For understanding behavior, focus on the macro families and on how `rtw_chip_info` selects these tables, not on memorizing individual constants.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821a_table.h`
- Purpose: declaration header for RTL8821A table exports and power flows.
- Important symbols: externs for `rtw8821a_*_tbl`, `card_enable_flow_8821a[]`, `enter_lps_flow_8821a[]`, `card_disable_flow_8821a[]`, and `rtw8821a_rtw_pwr_track_tbl`.
- Dependencies: same pattern as the 8814A table header; assumes core struct types are already visible.
- Integration role: links `rtw8821a.c` to the data-only assets in `rtw8821a_table.c`.
- Risks: no logic, but the header surface defines what the chip implementation can legally consume.
- Study notes: compare against `rtw8814a_table.h`; 8821A exposes fewer RF paths and only one visible RF radio table.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821au.c`
- Purpose: USB transport wrapper for RTL8821A/8811A.
- Important symbols: `rtw_8821au_id_table[]` lists many Realtek and OEM USB IDs, each storing `&rtw8821a_hw_spec`; `rtw_8821au_driver` uses generic `rtw_usb_probe` and `rtw_usb_disconnect`.
- Dependencies: Linux USB/module APIs plus local `main.h`, `rtw8821a.h`, and `usb.h`.
- Integration role: enumerates supported USB dongles and routes them into the common 8821A chip implementation.
- Risks: functionality depends on the correctness/completeness of the VID:PID list; there is no per-device quirk handling in this file.
- Study notes: structurally identical to `rtw8814au.c`; the value here is the ID coverage and the chip spec pointer.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821c.c`
- Purpose: core RTL8821C implementation for efuse parsing, PHY/MAC/channel setup, power tracking, coexistence, beamforming hooks, power sequencing, interface PHY parameters, and exported hardware spec.
- Important symbols/configuration: `rtw8821c_read_efuse()` decodes `struct rtw8821c_efuse` into generic `rtw_efuse` fields and selects transport-specific MAC address layouts; `rtw8821c_phy_set_param()` powers/reset BB/RF, loads tables, applies crystal trim, caches channel-dependent TX filter params, initializes PHY/power tracking/beamforming; `rtw8821c_set_channel*()` programs BB/RF bandwidth/channel and CCK filter variants; `query_phy_status*()` parses page 0/1 PHY status reports; `rtw8821c_false_alarm_statistics()` snapshots and resets FA/CRC/CCA counters; `rtw8821c_do_iqk()` delegates IQK to firmware; `rtw8821c_pwr_track()` and helpers compute thermal delta, adjust swing/TXAGC, and optionally rerun IQK; `rtw8821c_ops` and `rtw8821c_hw_spec` expose the chip to the framework.
- Dependencies: broad coupling to shared `rtw88` subsystems: firmware, BF, regd, MAC/PHY helpers, RF accessors, coexistence logic, and table assets from `rtw8821c_table.h`.
- Integration role: unlike 8821A, much more logic is local here instead of delegated to `rtw88xxa`; this file is both the chip-policy layer and a reference model for 8821A coexistence/power-tracking data.
- Risks: many behaviors depend on efuse-derived `rfe_option`, transport type, and regulatory helpers, so misparsed efuse data can redirect RF path, antenna switch, or TX filter programming. Hardware programming is dominated by register constants and magic values, especially in channel setup and coexistence. The visible code includes several “not sure what [0] stands for” comments in queue tables, which flags partial uncertainty in data interpretation.
- Study notes: good entry points are `rtw8821c_hw_spec`, then `rtw8821c_ops`, then `rtw8821c_phy_set_param()`/`rtw8821c_set_channel()`/`rtw8821c_pwr_track()`. This file also explains where 8821A borrowed coexistence tables from.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821c.h`
- Purpose: RTL8821C public definitions: efuse layouts, helper write macro, PHY-status decoders, and many chip-specific register/bit constants.
- Important symbols/configuration: `struct rtw8821c_efuse` with transport-specific unions (`rtw8821ce_efuse`, `rtw8821cu_efuse`, `rtw8821cs_efuse`) defines the binary efuse ABI used by `rtw8821c_read_efuse()`; `rtw_write32s_mask()` duplicates masked writes across mirrored register blocks; `GET_PHY_STAT_P0_*` and `GET_PHY_STAT_P1_*` macros decode packed PHY-status words; the large constant block defines channel/CCA/filter/PTA/RFE control registers and masks.
- Dependencies: Linux byteorder helpers, generic `rtw_dev`/register accessors, and broader `rtw88` type definitions.
- Integration role: this header is the contract between raw 8821C silicon formats and the C implementation; it supplies the packed-memory schema and the register namespace.
- Risks: efuse structs are packed and bitfield-sensitive, so layout correctness is ABI-critical. The helper macro `rtw_write32s_mask()` assumes mirrored layouts only for `0xC00-0xCFF`; misuse outside that range is guarded by `BUILD_BUG_ON`.
- Study notes: this file is the best source for understanding what `rtw8821c.c` is reading/writing. The efuse union is especially useful when mapping transport-specific address placement.
