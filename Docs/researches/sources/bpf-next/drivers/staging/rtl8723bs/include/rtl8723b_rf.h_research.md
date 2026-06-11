# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_rf.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_rf.h`
- Purpose/role: 8723B RF6052-specific RF configuration entry points: `PHY_RF6052_Config8723B` and `PHY_RF6052SetBandwidth8723B`.
- Risks/study: tiny interface, but it is the actual RF backend behind channel-width changes. Study with `hal_phy_cfg.h` and `rtw_rf.h` to confirm enum/value mapping.
