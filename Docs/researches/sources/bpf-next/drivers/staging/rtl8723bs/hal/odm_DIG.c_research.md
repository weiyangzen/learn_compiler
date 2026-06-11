# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DIG.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DIG.c`
Implements DIG, false-alarm accounting, NHM/adaptivity, and CCK packet-detect threshold control. Important symbols are `odm_DIGInit`, `odm_DIG`, `odm_DIGbyRSSI_LPS`, `odm_FalseAlarmCounterStatistics`, `odm_FAThresholdCheck`, `odm_ForbiddenIGICheck`, `odm_AdaptivityInit`, `odm_Adaptivity`, and `ODM_Write_CCK_CCA_Thres`. Dependencies: `struct dig_t`, `false_ALARM_STATISTICS`, many 11n BB register macros, and `SupportAbility` bits. Integration role: main baseband receive-sensitivity tuning logic called from `ODM_DMWatchdog`. Risks/study notes: heavy magic-number tuning, many behaviors depend on externally updated counters and pointers, and adaptivity/lower-bound search directly bangs EDCCA-related registers.
