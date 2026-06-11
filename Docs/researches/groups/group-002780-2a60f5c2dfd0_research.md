## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_nphy.c`
- Purpose: owns the N-PHY table payloads plus all table I/O helpers, init dispatch, and table-selection logic for Broadcom 802.11n chips in `b43`; most of the file is revision/band/radio-specific calibration, training, gain, PAPD, and lookup data.
- Important symbols: `b43_ntab_read/_write/_read_bulk/_write_bulk()` encode typed table MMIO access via `B43_NPHY_TABLE_*`; `b43_nphy_tables_init()` selects `rev0/rev3/rev7/rev16` loaders; `b43_nphy_get_tx_gain_table()`, `b43_ntab_get_rf_pwr_offset_table()`, `b43_nphy_get_gain_ctl_workaround_ent()`, and `b43_nphy_get_rf_ctl_over_rev7()` pick static tuning data from PHY/radio/SPROM state.
- Dependencies/integration: depends on `b43.h`, `tables_nphy.h`, `phy_common.h`, `phy_n.h`, `struct b43_wldev`, SPROM FEM fields, current band helpers, chip IDs, and lower-level `b43_phy_*` register access; table macros from the header define the ABI between raw arrays and hardware table addresses.
- Risks/study notes: almost all behavior is encoded as opaque magic constants copied/extracted from vendor drivers or MMIO dumps; bulk helpers cast `u8 *` to `u16/u32 *` directly, so they assume native endianness/alignment; chip `43224 rev1` has explicit broken auto-increment workarounds; `nphy_gain_ctl_workaround` entries are mutable static objects modified per call, so state can accumulate across callers; the dead-code `assert_ntab_array_sizes()` call is a compile-time size guard idiom, not runtime logic.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_nphy.h`
- Purpose: declares the N-PHY table API, table-address encoding macros, fixed table sizes, and small data structures shared with the N-PHY implementation.
- Important symbols/configuration: `B43_NTAB{8,16,32}` packs table number, offset, and width into one `u32`; structs such as `nphy_txiqcal_ladder`, `nphy_rf_control_override_rev{2,3,7}`, and `nphy_gain_ctl_workaround_entry` describe calibration and RF override layouts consumed by `tables_nphy.c`.
- Dependencies/integration: included by N-PHY code and any caller needing table offsets or exported calibration arrays like `tbl_iqcal_gainparams`, `ladder_lo`, `tbl_tx_filter_coef_rev4`, or gain/RF workaround lookups.
- Risks/study notes: the header exposes many raw numeric table IDs/sizes instead of stronger typed enums; `b43_nphy_get_gain_ctl_workaround_ent()` returns a writable global entry, matching the implementation’s mutable behavior; size macros are part of the hardware-facing contract and must track array lengths exactly.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_ht.c`
- Purpose: provides HT-PHY table contents, typed HT table MMIO helpers, and a single bulk initializer `b43_phy_ht_tables_init()` for 802.11n HT PHY variants.
- Important symbols: `b43_httab_read/_write/_read_bulk/_write_bulk()` mirror the N-PHY access pattern but use `B43_PHY_HT_TABLE_*`; `b43_httab_write_few()` is a varargs convenience writer; `b43_httab_0x1a_0xc0_late` is exported separately for later programming.
- Dependencies/integration: depends on `tables_phy_ht.h` for the HT table encoding macros and late-table size constant, and on common PHY register helpers from `b43.h`/`phy_common.h`; init uploads fixed tables into numbered HT hardware tables and is likely called from HT PHY bring-up code.
- Risks/study notes: tables are still mostly vendor-derived magic constants with minimal semantic naming; bulk access shares the same cast/alignment/native-endian assumptions as N-PHY helpers; only one explicit `BUILD_BUG_ON` guards late-table size, so other table lengths rely on manual consistency.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_ht.h`
- Purpose: small interface header for HT-PHY table access and initialization.
- Important symbols/configuration: `B43_HTTAB_TYPEMASK` plus `B43_HTTAB{8,16,32}` define the packed offset format; exports the read/write helpers, `b43_phy_ht_tables_init()`, and `b43_httab_0x1a_0xc0_late`.
- Dependencies/integration: consumers need `struct b43_wldev` from other headers; this file is the ABI layer between HT-PHY callers and `tables_phy_ht.c`.
- Risks/study notes: minimal abstraction beyond raw macros; late-table size is exposed as a hardcoded constant that must stay synchronized with the backing array.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_lcn.c`
- Purpose: implements LCN-PHY table payloads, typed table accessors, and LCN bring-up helpers for static tables, TX gain programming, RF power table handling, and PAPD compensation cleanup.
- Important symbols: `struct b43_lcntab_tx_gain_tbl_entry` packs per-step TX gain components; `b43_phy_lcn_upload_static_tables()`, `b43_phy_lcn_load_tx_gain_tab()`, `b43_phy_lcn_load_rfpower()`, `b43_phy_lcn_rewrite_rfpower_table()`, `b43_phy_lcn_clean_papd_comp_table()`, and `b43_phy_lcn_tables_init()` form the init sequence.
- Dependencies/integration: uses `B43_PHY_LCN_TABLE_*` registers, SPROM FEM/BT boardflags, current band detection, and board-specific TX gain / software-control tables; table `0x7` offsets `0xc0`, `0x140`, and `0x240` are the main TX-power-related integration points.
- Risks/study notes: support is narrow and board-specific, with explicit error logs for unknown TX gain or SW control tables; `b43_phy_lcn_load_rfpower()` contains a visible `TODO` for computing table `0x240` values, so current behavior only reads source tables and then rewrites existing entries; like the other table helpers, bulk casts assume native layout.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_lcn.h`
- Purpose: declares LCN-PHY table encoding macros and the LCN table API.
- Important symbols/configuration: `B43_LCNTAB{8,16,32}` encodes table/offset/width; `B43_LCNTAB_TX_GAIN_SIZE` fixes the expected gain-table length.
- Dependencies/integration: provides the interface used by LCN PHY init code and by any caller that needs raw LCN table access.
- Risks/study notes: like the other table headers, it exposes raw packed constants rather than typed descriptors; `B43_LCNTAB_TX_GAIN_SIZE` is central because multiple loops assume exactly 128 entries.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/wa.c`
- Purpose: legacy PHY workaround layer for non-N Broadcom PHYs, mainly G-PHY; it programs register/table tweaks for gains, RSSI, AGC, CRS thresholds, analog settings, noise/rotor/retard tables, and board-specific fixes.
- Important symbols: public entry points are `b43_wa_initgains()` and `b43_wa_all()`; internal helpers like `b43_wa_altagc()`, `b43_wa_nft()`, `b43_wa_nst()`, `b43_wa_boards_g()`, and `b43_wa_cpll_nonpilot()` apply revision-specific workarounds using OFDM/G tables from `tables.h`.
- Dependencies/integration: depends on `main.h`, `tables.h`, `phy_common.h`, and low-level PHY/radio/ofdm/gtab accessors; `b43_wa_all()` dispatches only for `B43_PHYTYPE_G`, then always applies the nonpilot CPLL workaround.
- Risks/study notes: this code is heavily revision- and board-gated with many unexplained magic values and stale comments (`FIXME`, `XXX review`, “No N PHY support so far”); unsupported revisions/types hit `B43_WARN_ON`, so behavior outside the encoded cases is intentionally incomplete; it is separate from the N/HT/LCN table code despite living in the same driver area.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/wa.h`
- Purpose: tiny header exposing the workaround entry points.
- Important symbols/configuration: declares `b43_wa_initgains()` and `b43_wa_all()`.
- Dependencies/integration: included by code that triggers legacy PHY workaround programming during device/PHY initialization.
- Risks/study notes: no type-specific guards are visible here; callers must know that the implementation is effectively G-PHY-focused and warns on other PHY types.
