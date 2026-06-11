# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_nphy.c

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_nphy.c`
- Purpose: owns the N-PHY table payloads plus all table I/O helpers, init dispatch, and table-selection logic for Broadcom 802.11n chips in `b43`; most of the file is revision/band/radio-specific calibration, training, gain, PAPD, and lookup data.
- Important symbols: `b43_ntab_read/_write/_read_bulk/_write_bulk()` encode typed table MMIO access via `B43_NPHY_TABLE_*`; `b43_nphy_tables_init()` selects `rev0/rev3/rev7/rev16` loaders; `b43_nphy_get_tx_gain_table()`, `b43_ntab_get_rf_pwr_offset_table()`, `b43_nphy_get_gain_ctl_workaround_ent()`, and `b43_nphy_get_rf_ctl_over_rev7()` pick static tuning data from PHY/radio/SPROM state.
- Dependencies/integration: depends on `b43.h`, `tables_nphy.h`, `phy_common.h`, `phy_n.h`, `struct b43_wldev`, SPROM FEM fields, current band helpers, chip IDs, and lower-level `b43_phy_*` register access; table macros from the header define the ABI between raw arrays and hardware table addresses.
- Risks/study notes: almost all behavior is encoded as opaque magic constants copied/extracted from vendor drivers or MMIO dumps; bulk helpers cast `u8 *` to `u16/u32 *` directly, so they assume native endianness/alignment; chip `43224 rev1` has explicit broken auto-increment workarounds; `nphy_gain_ctl_workaround` entries are mutable static objects modified per call, so state can accumulate across callers; the dead-code `assert_ntab_array_sizes()` call is a compile-time size guard idiom, not runtime logic.
