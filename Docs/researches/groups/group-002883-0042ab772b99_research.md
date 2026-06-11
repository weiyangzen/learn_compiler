## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/reg.h`
Purpose: shared hardware register map and bitfield definitions for `rtw88` Realtek chips. It is effectively the low-level hardware ABI used by common code and chip-specific drivers.

Important symbols/configuration:
- Register offsets cover power/clock (`REG_SYS_FUNC_EN`, `REG_MCUFW_CTRL`), DMA/queueing (`REG_TXDMA_PQ_MAP`, `REG_RQPN*`), MAC/RX/TX control (`REG_CR`, `REG_RCR`), coexistence (`REG_BT_COEX_*`, `LTE_*`), BB/RF control, USB PHY access, and RF register numbers.
- Field helpers encode/decode packed values, e.g. `BIT_VENDOR_ID(x)`, `BIT_GET_CHIP_VER(x)`, `BIT_RXPSF_*`, `BIT_RQPN_*`.
- Convenience masks such as `FW_READY`, `MAC_TRX_ENABLE`, `DIS_DPD_RATEALL` are used as composite status/control words.

Dependencies:
- Relies on kernel bit macros like `BIT()`, `GENMASK()`, and mask constants such as `MASKBYTE0`.
- Consumed by both common code and chip drivers like `rtw8703b.c` and `rtw8723d.c`.

Integration role:
- Centralizes numeric register/bit constants so higher-level helpers can perform MMIO/RF transactions without embedding magic numbers.

Risks:
- Many aliases reuse the same offsets for variant-specific meanings (`REG_SYS_PW_CTRL`/`REG_APS_FSMCO`, `REG_BCNQ_BDNY_V1`/`REG_BCNQ_BDNY`).
- There are duplicate defines (`REG_WLRF1`, `REG_CR`, `BIT_APP_PHYSTS`), which are harmless if identical but make auditing harder.
- Semantic correctness depends on chip generation; using the wrong bit on the wrong chip is an easy failure mode.

Study notes:
- Read this as a hardware dictionary, not logic.
- Track which registers are used by each chip driver; the same offset often has family-specific interpretation.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/regd.c`
Purpose: regulatory-domain management for `rtw88`, including country-code lookup, cfg80211 notifier handling, and per-band txpower region selection.

Important symbols/configuration:
- `rtw_reg_map[]`: static alpha2-to-`rtw_regulatory` table mapping countries to 2G/5G txpower regimes.
- `rtw_reg_ww`: worldwide fallback when efuse country is invalid/unknown.
- State handlers: `rtw_regd_mgmt_worldwide`, `rtw_regd_mgmt_programmed`, `rtw_regd_mgmt_setting`.
- Public API: `rtw_regd_init()`, `rtw_regd_hint()`, `rtw_regd_get()`, `rtw_regd_srrc()`, `rtw_regd_has_alt()`.

Dependencies:
- `main.h`/`regd.h` for driver structs and enums.
- cfg80211/mac80211 types: `wiphy`, `regulatory_request`, `regulatory_hint()`, `NL80211_*`.
- PHY hooks: `rtw_phy_adaptivity_set_mode()` and `rtw_phy_set_tx_power_level()`.

Integration role:
- `rtw_regd_init()` is meant before `ieee80211_register_hw()`.
- `rtw_regd_hint()` is meant after registration, triggering cfg80211 with efuse country if programmed.
- Notifier updates driver-local regulatory state and immediately reapplies adaptivity and tx power on the current channel.
- `rtw_regd_get()` is the bridge from current band to per-band txpower region tables elsewhere.

Risks:
- Unknown country codes silently degrade to worldwide.
- State machine only accepts certain initiator/state combinations; other requests are ignored by design.
- `rtw_regd_alt[regd]` assumes valid caller-provided `regd` indexing.
- Hardware capability handling only strips 80 MHz support; no other channel-width downgrades are visible here.

Study notes:
- The driver separates “what cfg80211 asked for” from “what txpower rule table to use”.
- The `REGULATORY_STRICT_REG`/`REGULATORY_COUNTRY_IE_IGNORE` toggling is central to how efuse-programmed countries are enforced vs user overrides.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/regd.h`
Purpose: public declarations for regulatory support and legacy channel-plan constants.

Important symbols/configuration:
- `enum rtw_chplan_id`: Realtek-specific channel-plan IDs.
- `enum country_code_type`: older country code categories.
- Compatibility aliases:
  - `IEEE80211_CHAN_NO_IBSS`
  - `IEEE80211_CHAN_PASSIVE_SCAN`
  both mapped to `IEEE80211_CHAN_NO_IR`.
- Declares `rtw_regd_*` APIs.

Dependencies:
- Needs `struct rtw_dev` from other headers.
- Uses kernel wireless flag macros.

Integration role:
- Thin interface layer used by the rest of `rtw88` to initialize and query regulatory handling.

Risks:
- Mostly declarative; the main risk is historical enum values drifting from firmware/efuse expectations.
- Alias macros preserve older semantics but can obscure the fact that cfg80211 now uses `NO_IR`.

Study notes:
- This header is small; the operational behavior is all in `regd.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b.c`
Purpose: chip support implementation for RTL8703B within `rtw88`, covering power sequencing, PHY/RF init, channel switching, PHY status parsing, IQK/power tracking, coexistence stubs, and the final `rtw_chip_info`.

Important symbols/configuration:
- Static tuning constants for WLAN timing, aggregation, TBTT, RSSI steps, OFDM/CCK swing tables.
- Power-sequence tables (`trans_*_8703b`) and flow arrays (`card_enable_flow_8703b`, `card_disable_flow_8703b`).
- Queue/page layout: `page_table_8703b`, `rqpn_table_8703b`.
- Efuse handling: `rtw8703b_read_efuse()` wraps `rtw8723x_read_efuse()` and optionally fills MAC from devicetree via `of_get_mac_address()`.
- PHY bring-up: `rtw8703b_phy_set_param()`.
- Channel programming split across RF/MAC/BB: `rtw8703b_set_channel_rf()`, `rtw8703b_set_channel_bb()`, `rtw8703b_set_channel()`.
- PHY status parsers for CCK and OFDM rates.
- Calibration/power tracking:
  - `rtw8703b_phy_calibration()` and large IQK helpers
  - `rtw8703b_pwr_track()` / `rtw8703b_phy_pwrtrack()`
- Coexistence hooks are mostly stubs except `rtw8703b_coex_set_rfe_type()`.
- `rtw8703b_hw_spec`: main integration object exported to bus glue.

Dependencies:
- Common subsystems: `main.h`, `mac.h`, `phy.h`, `rx.h`, `coex.h`, `debug.h`, `reg.h`.
- Shared 8723x helpers: efuse, MAC init, tx power index, LCK/IQK backup helpers, coexistence init.
- Tables from `rtw8703b_tables.h`.
- OF device tree for MAC fallback.

Integration role:
- Provides the chip-specific `ops` and static capabilities consumed by common `rtw88` core.
- Bus wrappers such as `rtw8723cs.c` bind devices to `rtw8703b_hw_spec`.
- Reuses much of the 8723x family support, but overrides tables and some calibration logic for 8703B specifics.

Risks:
- Several comments mark incomplete or uncertain behavior: unsupported power track types, coexistence TX power/RX gain stubs, uncertain USB support, uncertain `btg_reg`, and vendor-driver-derived magic values.
- Only path A is calibrated for IQK/power tracking even though some code still touches path B RF config; this asymmetry matters.
- Hardware behavior depends heavily on large literal tables and register sequences with little validation.
- Spur notch handling only covers a small channel subset and warns on unexpected use.

Study notes:
- This file is the best place to understand the RTL8703B delta from RTL8723D.
- The final `rtw_chip_info` is the summary map: firmware names, buffer sizes, feature flags, tables, coexistence policy, and operation hooks.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b.h`
Purpose: RTL8703B-specific declarations shared between the implementation and other files.

Important symbols/configuration:
- `extern const struct rtw_chip_info rtw8703b_hw_spec`.
- PHY-status layout:
  - `struct phy_rx_agc_info`
  - `struct phy_status_8703b`
- Bitfield helpers for CCK AGC parsing: `VGA_BITS`, `LNA_L_BITS`, `LNA_H_BIT`, `BIT_LNA_H_MASK`, `BIT_LNA_L_MASK`.
- Register/bit definitions used by the 8703B driver but not in common headers, e.g. `REG_BB_AMP`, `BIT_MASK_RX_LNA`, `REG_IQK_RDY`.
- Aggregation burst constants for RXDMA mode.

Dependencies:
- Includes `rtw8723x.h` and depends on kernel endianness macros and packed bitfields.

Integration role:
- Encodes the exact PHY-status binary layout needed by `query_phy_status_*` in `rtw8703b.c`.
- Adds just enough chip-local register metadata to avoid polluting common headers.

Risks:
- Packed bitfield structs are layout-sensitive and endian-sensitive; correctness depends on the hardware report format matching this definition.
- The comments explicitly note unknown register-purpose areas.

Study notes:
- Compare this header with `rtw8723d.h`: 8703B parses PHY status using a concrete struct, while 8723D uses extraction macros over page-based status formats.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.c`
Purpose: static initialization/configuration tables for RTL8703B MAC, AGC, BB, RF, BB power-group, and txpower limits.

Important symbols/configuration:
- `rtw8703b_bb_pg[]`: per-path/baseband power-group settings.
- `rtw8703b_txpwr_lmt[]`: tx power limits parameterized by regulatory domain, band, bandwidth, and rate section.
- `rtw8703b_mac[]`, `rtw8703b_agc[]`, `rtw8703b_bb[]`, `rtw8703b_rf_a[]`: raw register/value sequences.
- `RTW_DECL_TABLE_*` macros wrap arrays into `struct rtw_table` objects exported to the core.

Dependencies:
- `main.h`, `phy.h`, and declaration macros/types from the core table-loading infrastructure.
- Referenced by `rtw8703b_hw_spec`.

Integration role:
- `rtw_phy_load_tables()` and related common helpers consume these tables during chip initialization.
- `txpwr_lmt_tbl` feeds power-limit logic keyed by regulatory selection.

Risks:
- Pure data, but correctness is entirely table-driven; a single wrong literal can misconfigure RF/BB state.
- The tables are opaque without vendor documentation; maintainability is low.

Study notes:
- The comments above `rtw8703b_txpwr_lmt[]` explain the compact encoding; that is the main semantic clue for the txpower table.
- The MAC/AGC/BB/RF arrays are better treated as firmware-like blobs applied by common loaders.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.h`
Purpose: declarations for RTL8703B table objects exported from `rtw8703b_tables.c`.

Important symbols/configuration:
- Declares `rtw8703b_*_tbl` objects for BB PG, txpower limit, MAC, AGC, BB, and RF A tables.

Dependencies:
- Consumed by `rtw8703b.c`.

Integration role:
- Minimal interface allowing the chip descriptor to reference static tables.

Risks:
- None beyond keeping declarations synchronized with definitions.

Study notes:
- This is a manifest header only.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723cs.c`
Purpose: SDIO bus glue for devices identified as `RTW8723CS`, but wired to the RTL8703B hardware spec.

Important symbols/configuration:
- `rtw_8723cs_id_table[]` maps the SDIO device ID to `&rtw8703b_hw_spec`.
- `rtw_8723cs_driver` uses common SDIO entry points: `rtw_sdio_probe`, `rtw_sdio_remove`, `rtw_sdio_shutdown`, `rtw_sdio_pm_ops`.

Dependencies:
- Linux SDIO subsystem headers.
- Common `rtw88` SDIO layer in `sdio.h`.
- `rtw8703b_hw_spec`.

Integration role:
- This is the device-registration module that binds a bus-enumerated SDIO function to the 8703B chip implementation.

Risks:
- The surprising part is naming: `8723cs` uses `rtw8703b_hw_spec`, so model naming and silicon family naming are not one-to-one here.
- All hardware behavior depends on the correctness of that aliasing.

Study notes:
- For bus modules, the key question is always which `rtw_chip_info` they point to; here it is 8703B, not 8723D.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d.c`
Purpose: main RTL8723D chip implementation for `rtw88`, including PHY/RF init, channel switching, shutdown, PHY status parsing, IQK, CCK packet-detect tuning, power tracking, coexistence control, power sequences, interface PHY parameters, and exported `rtw_chip_info`.

Important symbols/configuration:
- Initialization constants for timing, aggregation, beacon/TBTT, LTR, swing tables.
- PHY bring-up in `rtw8723d_phy_set_param()`.
- PHY status uses page-dependent parsing (`query_phy_status_page0/page1`) rather than a packed struct.
- Channel switching split into RF/MAC/BB helpers with notch/spur logic for channels 13/14.
- IQK is more complete than 8703B:
  - per-path config via `struct rtw_8723d_iqk_cfg`
  - calibrates both `PATH_S1` and `PATH_S0`
  - fills both S1 and S0 IQK matrices.
- CCK packet-detect adjustment: `rtw8723d_phy_cck_pd_set()`.
- Coexistence support is richer:
  - debug pin muxing changes
  - RFE-type setup based on efuse and shared/non-shared antenna
  - WL TX power/RX gain adjustment hooks
- Power sequencing includes enable/disable flows for multiple interfaces.
- `phy_para_table_8723d` adds PCIe PHY params.
- `rtw8723d_hw_spec` is the integration hub exported to bus frontends.

Dependencies:
- Common subsystems: `main.h`, `coex.h`, `fw.h`, `tx.h`, `rx.h`, `phy.h`, `mac.h`, `reg.h`, `debug.h`.
- Shared 8723x family helpers in `rtw8723x.h`.
- Static tables from `rtw8723d_table.h`.

Integration role:
- Core chip description used by PCIe, SDIO, and USB wrappers (`rtw8723de.c`, `rtw8723ds.c`, `rtw8723du.c`).
- Supplies capability flags, table references, firmware path, coexistence policy, interface-specific power sequences, and operation callbacks.
- Acts as the fuller reference implementation for the 8723x/8703B family in this subset.

Risks:
- Extremely register- and magic-value-heavy; debugging requires close correlation with vendor sources/hardware docs.
- Many behaviors are time/polling sensitive (`check_hw_ready`, `mdelay`, `msleep`).
- Per-interface power sequences and coexistence pin controls are easy places for regressions.
- Some operations silently do nothing on unsupported efuse/power-track cases.

Study notes:
- If comparing chips, `rtw8723d.c` is the more complete implementation; `rtw8703b.c` appears partly derived from it with targeted simplifications.
- The `rtw_chip_info` tail is the quickest way to understand capabilities, coexistence tables, and which static assets are active.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d.h`
Purpose: RTL8723D-specific declarations for PHY status extraction and swing-table defaults.

Important symbols/configuration:
- `extern const struct rtw_chip_info rtw8723d_hw_spec`.
- PHY status extraction macros for page 0 and page 1 (`GET_PHY_STAT_P0_*`, `GET_PHY_STAT_P1_*`).
- Default swing indices: `RTW_DEF_OFDM_SWING_INDEX`, `RTW_DEF_CCK_SWING_INDEX`.
- `CCK_DFIR_NR` for channel-dependent DFIR backup arrays.

Dependencies:
- Includes `rtw8723x.h`.
- Uses `le32_get_bits()` and bit masks from kernel headers.

Integration role:
- Supports the PHY status parser and channel-setting logic in `rtw8723d.c`.

Risks:
- These macros hardcode binary layout assumptions over raw PHY status buffers; any format mismatch would misparse signal metrics.
- Page-based parsing means callers must know which page they received.

Study notes:
- Unlike 8703B, the PHY status format is abstracted as bit-extraction macros instead of a packed C struct.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d_table.c`
Purpose: static RTL8723D configuration tables for MAC, AGC, BB, BB power groups, RF A, and txpower limits.

Important symbols/configuration:
- `rtw8723d_mac[]`, `rtw8723d_agc[]`, `rtw8723d_bb[]`, `rtw8723d_rf_a[]`: hardware init scripts as raw register/value arrays.
- `rtw8723d_bb_pg[]`: BB power-group config pairs.
- `rtw8723d_txpwr_lmt[]`: txpower limits keyed by regd/band/bw/rate section/channel-like index.
- `RTW_DECL_TABLE_*` macros export the arrays as `struct rtw_table`.

Dependencies:
- Core table-loading macros/types from `main.h`/`phy.h`.
- Consumed by `rtw8723d_hw_spec`.

Integration role:
- Loaded by common init code to bring the chip to a vendor-tuned baseline.
- Provides txpower policy data used after regulatory selection.

Risks:
- Opaque literal tables are difficult to review; data-entry mistakes are high impact.
- The RF table includes embedded condition-like control words, so parsing is more complex than plain pairs.

Study notes:
- Treat these tables as structured firmware parameters.
- Compare with `rtw8703b_tables.c` to see family similarities and chip deltas.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723d_table.h`
Purpose: declaration header for RTL8723D table objects.

Important symbols/configuration:
- Declares `rtw8723d_mac_tbl`, `rtw8723d_agc_tbl`, `rtw8723d_bb_tbl`, `rtw8723d_bb_pg_tbl`, `rtw8723d_rf_a_tbl`, and `rtw8723d_txpwr_lmt_tbl`.

Dependencies:
- Used by `rtw8723d.c`.

Integration role:
- Lightweight interface between static table definitions and the chip descriptor.

Risks:
- Synchronization-only risk.

Study notes:
- No logic here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723de.c`
Purpose: PCIe bus glue for RTL8723DE.

Important symbols/configuration:
- `rtw_8723de_id_table[]` binds PCI ID `0xD723` to `&rtw8723d_hw_spec`.
- `rtw_8723de_driver` uses common PCI hooks: `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, `rtw_pci_err_handler`, and `rtw_pm_ops`.

Dependencies:
- Linux PCI subsystem and `pci.h`.
- `rtw8723d_hw_spec`.

Integration role:
- Registers the PCI driver that instantiates the shared 8723D chip implementation for PCIe devices.

Risks:
- Very thin wrapper; correctness rests on matching the right PCI ID to the right chip spec.

Study notes:
- This is bus registration only; all real hardware behavior lives in common PCI code and `rtw8723d.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723ds.c`
Purpose: SDIO bus glue for RTL8723DS variants.

Important symbols/configuration:
- `rtw_8723ds_id_table[]` includes 1-antenna and 2-antenna SDIO IDs, both using `&rtw8723d_hw_spec`.
- Driver uses common SDIO probe/remove/shutdown/PM hooks.

Dependencies:
- Linux SDIO subsystem.
- `rtw8723d_hw_spec` and common `sdio.h`.

Integration role:
- Connects SDIO-enumerated 8723DS hardware to the generic 8723D chip implementation.

Risks:
- Both antenna variants share the same chip spec here; differentiation must come from efuse/runtime data, not the ID table.

Study notes:
- Another example where bus-facing product naming is narrower than the shared chip logic underneath.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723du.c`
Purpose: USB bus glue for RTL8723DU and one listed Edimax device.

Important symbols/configuration:
- `rtw_8723du_id_table[]` matches Realtek VID/PID `0xd723` and Edimax `0x7392:0xd611`, both pointing to `&rtw8723d_hw_spec`.
- Probe delegates to `rtw_usb_probe`; disconnect uses `rtw_usb_disconnect`.

Dependencies:
- Linux USB subsystem and common `usb.h`.
- `rtw8723d_hw_spec`.

Integration role:
- Registers the USB frontend for 8723D-based USB devices.

Risks:
- USB ID coverage is explicit and limited to listed devices.
- Like the other bus wrappers, all functional correctness depends on the shared chip spec matching the actual silicon.

Study notes:
- The only local logic is the trivial probe wrapper; this file exists mainly for USB ID binding and module metadata.
