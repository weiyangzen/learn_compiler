# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.c

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.c`
- Purpose: shared dynamic-management initialization for 8723AE/8723BE.
- Important symbols/config: `rtl8723_dm_init_dynamic_txpower`, `rtl8723_dm_init_edca_turbo`, `rtl8723_dm_init_dynamic_bb_powersaving`. They reset `dynamic_txhighpower_lvl`, EDCA turbo flags, and BB power-save state in `rtl_priv->dm` / `dm_pstable`.
- Dependencies/integration: exported GPL symbols for chip-specific DM code; includes `../rtl8723ae/dm.h` for shared enums like `TXHIGHPWRLEVEL_*`, `CCA_MAX`, `RF_MAX`.
- Risks/study notes: this file only initializes state, it does not enforce policy. Call-order matters because later TX-power code in `rf.c` reads these fields.
