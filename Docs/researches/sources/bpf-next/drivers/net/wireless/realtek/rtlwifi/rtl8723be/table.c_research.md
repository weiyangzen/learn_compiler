# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.c

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.c`
- Purpose: compiled-in hardware init tables for RTL8723BE baseband, MAC, AGC, and radio configuration.
- Important symbols/config: arrays `RTL8723BEPHY_REG_1TARRAY`, `RTL8723BEPHY_REG_ARRAY_PG`, `RTL8723BE_RADIOA_1TARRAY`, `RTL8723BEMAC_1T_ARRAY`, `RTL8723BEAGCTAB_1TARRAY` and their `*_LEN` exports. These are address/value streams, with some sentinel-looking control words such as `0x80002000`, `0x90003000`, `0xA0000000`.
- Dependencies/integration: consumed by PHY/RF initialization code, likely through helper parsers referenced from `rf.c` and local PHY code not shown. `table.h` exposes them.
- Risks/study notes: contents are opaque magic constants tied to chip bring-up and calibration. The non-register control words imply a custom interpreter format; readers should locate that parser before modifying any sequence.
