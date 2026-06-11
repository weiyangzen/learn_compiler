# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/Kconfig

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/Kconfig`
- Purpose: Build-time configuration for the WCN36XX driver and its debugfs support.
- Important symbols/config: `CONFIG_WCN36XX`, `CONFIG_WCN36XX_DEBUGFS`; dependencies on `MAC80211`, `HAS_DMA`, `QCOM_WCNSS_CTRL`, `RPMSG`.
- Dependencies/config: Kconfig only.
- Integration role: Gates compilation of the Qualcomm WCN3660/3680 mobile chipset driver and optional debugfs hooks.
- Risks: Optional dependencies are expressed as `FOO || FOO=n`, allowing build without the provider but not runtime functionality.
- Study notes: Module name is `wcn36xx`.
