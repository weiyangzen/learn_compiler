# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a.h

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a.h`
Hardware ABI header for GK20A/GM20B-style PLL programming: register offsets, bitfields, `GK20A_CLK_GPC_MDIV`, and core structs `gk20a_clk_pllg_params`, `gk20a_pll`, and `gk20a_clk`. Inline helpers `gk20a_pllg_is_enabled()` and `gk20a_pllg_n_lo()` encode assumptions reused by multiple implementations. Study note: this file is the register contract for `gk20a.c`, `gm20b.c`, `gp10b.c`, and devfreq code.
