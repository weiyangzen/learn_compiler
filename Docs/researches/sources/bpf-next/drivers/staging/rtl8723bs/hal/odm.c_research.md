# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm.c`
Top-level ODM implementation file. It defines OFDM/CCK swing tables, initializes shared ODM self-state, handles rate-adaptation mask selection, RSSI aggregation/reporting, software antenna-detect init, TX power tracking init/check, and the generic `ODM_CmnInfo*` APIs. Important symbols are `ODM_DMInit`, `ODM_DMWatchdog`, `ODM_Get_Rate_Bitmap`, `ODM_RAStateCheck`, `ODM_CmnInfoInit`, `ODM_CmnInfoHook`, `ODM_CmnInfoPtrArrayHook`, and `ODM_CmnInfoUpdate`. Dependencies span nearly every ODM submodule through `odm_precomp.h`. Integration role: ODM coordinator called from `rtl8723b_dm.c` and packet-phy parsing paths. Risks/study notes: `IS_STA_VALID(pSta)` is only a non-NULL check, so stale pointers are a concern; watchdog behavior is heavily gated by `SupportAbility` bits and external pointer hooks being correctly installed.
