# Research: sources/bpf-next/drivers/devfreq/imx8m-ddrc.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/imx8m-ddrc.c`
- i.MX8M DDRC frequency driver: coordinates TF-A/firmware-driven DRAM DVFS with Linux clock tree updates, matching firmware-reported frequency metadata to DT OPPs and exposing the domain through `userspace` governor.
- Important symbols: firmware API is `IMX_SIP_DDR_DVFS`; `imx8m_ddrc_init_freq_info()` collects up to four entries with target rate and mux-parent indices; `imx8m_ddrc_set_freq()` pre-enables new mux parents, invokes the SMC switch, updates clk parents afterwards, and refreshes PLL rate cache.
- Integration/risk notes: DT OPPs unsupported by firmware are disabled at probe; frequency matching tolerates slight MT/s rounding differences; parent-index validation is strict, and failures after SMC can leave firmware-switched clocks with Linux only partially updated, so post-switch readback is critical.
