# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_phycfg.c

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_phycfg.c`
- Purpose: BB/RF register access layer plus MAC/BB/RF configuration sequencing, Tx power index programming, and channel/bandwidth switching logic.
- Important symbols: `PHY_QueryBBReg_8723B`, `PHY_SetBBReg_8723B`, `PHY_QueryRFReg_8723B`, `PHY_SetRFReg_8723B`, `PHY_MACConfig8723B`, `PHY_BBConfig8723B`, `PHY_RFConfig8723B`, `PHY_SetTxPowerLevel8723B`, `PHY_SetSwChnlBWMode8723B`.
- Dependencies/integration: depends on register definitions from `Hal8192CPhyReg.h`, shared HAL state in `hal_com_data`, and ODM header-driven configuration entry points such as `ODM_ConfigBBWithHeaderFile` and `ODM_ConfigRFWithHeaderFile`.
- Risks/study notes: RF serial access is synchronous and delay-heavy; several helpers still touch both RF paths even though RF6052 init later sets `NumTotalRFPath = 1`; `PHY_HandleSwChnlAndSetBW8723B` updates global channel/BW state before doing the hardware change and manually rolls back only on stop/remove paths.
