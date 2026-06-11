# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_dm.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_dm.c`
Chip-specific dynamic-mechanism orchestration for RTL8723B. It initializes and populates `dm_odm_t`, selects supported ODM abilities, hooks live driver pointers into ODM, runs the main watchdog, and provides the reduced LPS watchdog path. Important symbols are `rtl8723b_InitHalDm`, `rtl8723b_HalDmWatchDog`, `rtl8723b_HalDmWatchDog_in_LPS`, `rtl8723b_init_dm_priv`, `Init_ODM_ComInfo_8723b`, and `Update_ODM_ComInfo_8723b`. Dependencies: `hal_com_data`, `dm_priv`, `mlme`/`pwrctrl`/traffic state, BT coexistence helpers, and the generic ODM entry points from `odm.c`. Integration role: adapter-level bridge that turns driver runtime state into ODM inputs and schedules ODM work. Risks/study notes: ability bits are assembled in stages, so init order matters; pointer hooks installed here are prerequisites for most ODM modules; LPS path intentionally does much less than full watchdog execution.
