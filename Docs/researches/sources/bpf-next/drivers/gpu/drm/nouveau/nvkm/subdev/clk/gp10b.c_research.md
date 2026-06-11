# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gp10b.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gp10b.c`
Pascal Tegra backend that stops doing direct PLL math and instead treats the GPU clock as a Linux `struct clk`. `gp10b_clk_calc()` rounds through `clk_round_rate()`, `gp10b_clk_prog()` applies with `clk_set_rate()`, and init intentionally starts at the highest static pstate to match BPMP defaults before devfreq takes over. Integration is much simpler than GK20A/GM20B but depends on external clock-provider behavior; risk is that rounded rates may not match requested pstates exactly.
