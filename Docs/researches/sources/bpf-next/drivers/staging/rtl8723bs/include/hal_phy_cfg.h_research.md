# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy_cfg.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy_cfg.h`
- Purpose/role: public prototypes for 8723B PHY/BB/RF configuration and channel/power control. Key APIs are `PHY_{Query,Set}{BB,RF}Reg_8723B`, `PHY_BBConfig8723B`, `PHY_RFConfig8723B`, `PHY_MACConfig8723B`, `PHY_SetTxPowerLevel8723B`, and `PHY_SetSwChnlBWMode8723B`; constants like `MAX_STALL_TIME`, `MAX_AGGR_NUM` shape polling/limits.
- Risks/study: these functions sit on the hardware boundary, so register semantics and timing matter more than local types. Trace callers from HAL init/channel-switch paths and confirm `enum channel_width` compatibility when changing signatures.
