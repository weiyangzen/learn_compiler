# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a.c`
Tegra GK20A backend built around a single GPC PLL (`PLLG`) and static pstates rather than BIOS-derived performance tables. Key logic is `gk20a_pllg_calc_mnp()` for exhaustive M/N/PL search, `gk20a_pllg_slide()` for dynamic NDIV ramps, `gk20a_clk_init()` bootstrapping to the lowest rate, and automatic `gk20a_devfreq_init()`. It integrates Linux clock input (`clk_get_rate` via Tegra), devfreq, and the generic nvkm state machine; risks are hardware-timed delays/polls, custom divider mapping via `_pl_to_div`, and only one exposed domain (`nv_clk_src_gpc`).
