# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DynamicBBPowerSaving.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DynamicBBPowerSaving.c`
Implements dynamic RF/baseband power-saving mode selection using RSSI thresholds and a small register snapshot/restore set. Key functions are `odm_DynamicBBPowerSavingInit` and `ODM_RF_Saving`. Dependencies: `struct ps_t`, PHY register accessors, and patch-ID-based threshold override (`PatchID == 40`). Integration role: optional ODM power-save mechanism toggled via `SupportAbility` and invoked from broader ODM flows. Risks/study notes: register save/restore is manual and partial; mis-ordering or missing init can leave altered RF settings behind.
