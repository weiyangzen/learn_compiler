# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a_devfreq.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a_devfreq.c`
Implements Tegra devfreq integration using PMU idle counters as utilization signals and `DEVFREQ_GOV_SIMPLE_ONDEMAND` as policy. Important pieces are PMU counter register definitions, `gk20a_devfreq_update_utilization()`, `gk20a_devfreq_target()` mapping a requested frequency back to the nearest static pstate, and `gk20a_devfreq_init()` registering OPPs and the devfreq device. Dependencies include DRM-managed allocation, `struct nouveau_drm`, Tegra MMIO mapping, and `nvkm_clk_ustate()`; risks are utilization saturation on overflow, no OPP add error handling, and a hard-coded polling/threshold policy.
