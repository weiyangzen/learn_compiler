# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gm20b.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gm20b.c`
GM20B extends GK20A with noise-aware PLL/DVFS support: fractional SDM programming, voltage-dependent DFS coefficients, fuse-based calibration, and safe intermediate frequencies during voltage transitions. Core symbols are `gm20b_dvfs_calc_det_coeff()`, `gm20b_dvfs_calc_ndiv()`, `gm20b_pllg_program_mnp_slide()`, `gm20b_clk_prog()`, and speedo-dependent constructor logic choosing between legacy and noise-aware implementations. It integrates voltage tables, Tegra fuse data, devfreq, and GK20A helpers; risks are many hardware-magic constants, delicate sequencing around voltage/frequency changes, and fallback behavior when fused parameters are absent.
