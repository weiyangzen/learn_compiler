# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_reg.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_reg.h`
Secondary, more generic register/mask macro catalog used outside the 11n-specific mapping layer. It names MAC/BB/RF registers like `ODM_EDCA_BE_PARAM`, `ODM_OFDM_FA_CNT*`, `ODM_TXAGC_A_*`, and `RF_T_METER_NEW`. Integration role: shared register constants for helper code that does not go through `ODM_REG()`. Study note: overlaps conceptually with `odm_RegDefine11N.h`, so callers must know which naming scheme they are using.
