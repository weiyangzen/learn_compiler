# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_ht.c

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_ht.c`
- Purpose: provides HT-PHY table contents, typed HT table MMIO helpers, and a single bulk initializer `b43_phy_ht_tables_init()` for 802.11n HT PHY variants.
- Important symbols: `b43_httab_read/_write/_read_bulk/_write_bulk()` mirror the N-PHY access pattern but use `B43_PHY_HT_TABLE_*`; `b43_httab_write_few()` is a varargs convenience writer; `b43_httab_0x1a_0xc0_late` is exported separately for later programming.
- Dependencies/integration: depends on `tables_phy_ht.h` for the HT table encoding macros and late-table size constant, and on common PHY register helpers from `b43.h`/`phy_common.h`; init uploads fixed tables into numbered HT hardware tables and is likely called from HT PHY bring-up code.
- Risks/study notes: tables are still mostly vendor-derived magic constants with minimal semantic naming; bulk access shares the same cast/alignment/native-endian assumptions as N-PHY helpers; only one explicit `BUILD_BUG_ON` guards late-table size, so other table lengths rely on manual consistency.
