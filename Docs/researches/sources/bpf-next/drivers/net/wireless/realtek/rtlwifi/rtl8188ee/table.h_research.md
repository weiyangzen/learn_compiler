# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/table.h

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/table.h`
- Purpose: exports the hardware table arrays and their lengths.
- Important symbols: `RTL8188EEPHY_REG_1TARRAYLEN`, `RTL8188EEPHY_REG_ARRAY_PGLEN`, `RTL8188EE_RADIOA_1TARRAYLEN`, `RTL8188EEMAC_1T_ARRAYLEN`, `RTL8188EEAGCTAB_1TARRAYLEN`.
- Dependencies/integration: used by PHY/RF loaders to walk the static arrays in `table.c`.
- Risks/study notes: lengths are counts of `u32` elements, not bytes or logical entries; callers must divide appropriately for pair/triple formats.
