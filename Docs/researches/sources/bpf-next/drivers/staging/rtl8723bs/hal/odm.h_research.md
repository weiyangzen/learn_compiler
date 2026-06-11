# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm.h`
Primary ODM public header: constants, enums, support-bit definitions, PHY/packet/debug structs, antenna/diversity/power-tracking state structs, and the large `struct dm_odm_t`. Important items are `ODM_ASSOCIATE_ENTRY_NUM`, `enum odm_cmninfo_e`, support ability bits such as `ODM_BB_DIG`/`ODM_RF_TX_PWR_TRACK`, `struct odm_rf_cal_t`, and `struct dm_odm_t`. Dependencies include the submodule headers it aggregates (`odm_DIG.h`, `odm_DynamicBBPowerSaving.h`, `odm_CfoTracking.h`, etc.). Integration role: shared ABI-like contract between ODM implementation files and the rest of the driver. Study note: `dm_odm_t` is the central mutable state object; understanding which members are owned vs hooked pointers is critical.
