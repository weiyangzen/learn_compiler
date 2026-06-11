# Research: sources/bpf-next/drivers/mmc/host/sdhci-st.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-st.c`
- Purpose: STMicroelectronics SoC SDHCI glue for Arasan-based controllers, including FlashSS/MMCSS companion register programming, delay/DLL setup, reset/clock management, and suspend/resume.
- Important symbols/configuration: `struct st_mmc_platform_data` stores reset, interconnect clock, and optional top delay register mapping; `st_mmcss_cconfig()` programs capability/config registers for STiH407-compatible hardware based on parsed MMC caps and `f_max`; `st_mmcss_set_static_delay()`, `st_mmcss_set_dll()`, and `st_mmcss_lock_dll()` manage timing paths; `sdhci_st_set_uhs_signaling()` couples UHS mode selection with static/dynamic delay programming.
- Dependencies/integration: uses `sdhci-pltfm`, reset/clock frameworks, OF matching (`"st,sdhci"` plus compatible check for `"st,sdhci-stih407"`), and standard host add/remove/PM flows.
- Risks: capability programming is partly synthetic and pushed into sideband FlashSS registers before host registration; DLL lock is only checked above 90 MHz and uses a jiffies timeout; remove/suspend paths assume reset and both clocks can be safely toggled after core suspend.
- Study notes: unlike thin wrappers, this driver materially defines the controller’s reported capabilities via sideband config writes, so host behavior depends on both SDHCI registers and ST-specific top-level glue state.
