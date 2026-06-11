# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a83t.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a83t.c`
- Purpose: CCU driver for A83T, covering dual CPU-cluster PLLs, a larger multimedia clock tree, and lock-register based PLL handling.
- Important symbols/configuration: `CCU_SUN8I_A83T_LOCK_REG`, separate `pll_c0cpux_clk`/`pll_c1cpux_clk`, custom `pll_audio_clk` with fixed post-div and SDM, `ahb2_clk`, `cci400_clk`, `sun8i_a83t_cpu_pll_fixup()`, and large clock/reset inventories.
- Dependencies: clock framework, sunxi-ng CCU helpers, and `ccu-sun8i-a83t.h`.
- Integration role: probe enforces audio d1/d2 settings and clears CPU PLL P-dividers before registering the CCU for `allwinner,sun8i-a83t-ccu`.
- Risks: several comments describe intentional model simplifications versus hardware reality; `sun8i_a83t_cpu_pll_fixup()` may overwrite existing PLL multiplier choices when P was set; no MIPI HDMI-mode support.
- Study notes: this file uses more handwritten `struct ccu_*` objects because the hardware diverges from simple macro templates; the lock register indirection is a key architectural difference from earlier SoCs.
