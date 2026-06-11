# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/phy.h

Source group: `group-002898-d488f651b9f5`
Grouped report: `Docs/researches/groups/group-002898-d488f651b9f5_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/phy.h`
Purpose: central PHY-layer interface/header for `rtw89`, combining register/address helpers, PHY/RF/BB constants, per-generation capability tables, data-layout structs for tx power and gain tables, and the public API used by implementation files.

Important symbols/configuration:
- Address/mask helpers: `RTW89_BBMCU_ADDR_OFFSET`, `RTW89_RF_ADDR_ADSEL_MASK`, `get_phy_*`/`get_phy_cond_*`, `phy_div()`.
- Rate masks encode supported legacy/HT/VHT/HE/EHT MCS bitmaps, e.g. `RA_MASK_*`.
- Tuning thresholds are hard-coded here for CFO tracking, antenna diversity, CCX/environment monitor, DIG, PD thresholding, and EDCCA.
- `enum rtw89_phy_c2h_*`, `enum rtw89_phy_status_ie_type`, `enum rtw89_phy_status_bitmap` define firmware-to-host PHY message classes and PHY status parsing IDs.
- Generation abstraction is `struct rtw89_phy_gen_def`: per-chip hooks for CR base, CCX/physts/CFO register maps, PHY0/PHY1 offset calculation, BB gain config, BB wrap/channel-info init, and tx power programming.
- Tx-power table layouts differ by generation: `rtw89_txpwr_limit_ax/be`, `rtw89_txpwr_limit_ru_ax/be`, with page-size constants guarded by `BUILD_BUG_ON` in implementations.
- Inline wrappers like `rtw89_phy_write32()` add `phy->cr_base`; conversions like `rtw89_phy_txpwr_rf_to_bb()` depend on chip power-factor fields.

Dependencies:
- Pulls in `core.h`; most enums/struct fields depend on types defined there (`rtw89_dev`, `rtw89_chip_info`, `rtw89_chan`, `rtw89_reg*_def`, NSS/rate enums, RX types, etc.).
- Inline accessors rely on lower-level MMIO helpers `rtw89_write*`/`rtw89_read*`.
- Exported APIs are consumed by PHY init, tx power, RFK, RA, coexistence, and power-save flows.

Integration role:
- This is the contract layer between generic PHY code and chip/gen-specific implementations like `phy_be.c`.
- `rtwdev->chip->phy_def` selects runtime behavior; most callers should use the inline wrappers/hooks instead of hard-coding generation-specific addresses.
- RFK table macros (`RTW89_DECL_RFK_*`) define a data-driven mini-ABI for RF calibration scripts.

Risks:
- Heavy reliance on packed bitfields/macros means wrong enum values or page sizes can silently corrupt MMIO programming.
- Many defaults in subband mapping helpers fall back to 2G; unexpected enum values may degrade behavior rather than fail loudly.
- Function pointers in `rtw89_phy_gen_def` are assumed non-null for several operations (`preinit_rf_nctl`, tx power setters).

Study notes:
- Read this header as the taxonomy for the PHY subsystem: first constants/enums, then table/struct layouts, then inline access shims, then exported workflows.
- Track which APIs are generic versus generation-specific via `rtw89_phy_gen_ax/be/be_v1`.
