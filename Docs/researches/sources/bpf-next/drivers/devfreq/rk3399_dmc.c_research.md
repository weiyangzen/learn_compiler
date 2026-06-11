# Research: sources/bpf-next/drivers/devfreq/rk3399_dmc.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/rk3399_dmc.c`
- RK3399 DMC devfreq driver: combines a Rockchip devfreq-event source with regulator/clock control and secure monitor calls to scale DRAM frequency under `simple_ondemand`.
- Important symbols: `rk3399_dmcfreq_target()` resolves OPP, blocks PMU transitions, computes DDR idle/ODT timing arguments, optionally programs them through `ROCKCHIP_SIP_CONFIG_DRAM_SET_ODT_PD`, then sequences voltage/frequency updates and verifies resulting clock rate; status comes directly from `devfreq_event_get_event()`.
- Integration/risk notes: event device is mandatory and enabled for the driver lifetime except suspend; optional PMU syscon determines DDR type and ODT disable thresholds; secure monitor interactions and clock-rate verification are central failure points, and some OF properties are optional bounds rather than hard requirements.
