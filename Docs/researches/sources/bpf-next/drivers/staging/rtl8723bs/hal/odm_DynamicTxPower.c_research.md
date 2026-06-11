# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DynamicTxPower.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DynamicTxPower.c`
Very small initializer for dynamic TX power state in `dm_priv`. `odm_DynamicTxPowerInit()` disables dynamic TX power and sets both current and previous levels to `TxHighPwrLevel_Normal`. Dependencies: `hal_com_data` and `dm_priv`. Integration role: ODM init-time state reset; no runtime policy appears in this subset. Study note: functionality is mostly placeholder here.
