# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos2200.c

Source group: `group-001172-63028182881f`
Grouped report: `Docs/researches/groups/group-001172-63028182881f_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos2200.c`
Purpose: data-driven Common Clock Framework description for Exynos2200 CMU domains. It models multiple blocks in one file: `CMU_TOP`, `ALIVE`, `PERIS`, `CMGP`, `HSI0`, `PERIC0/1/2`, `UFS`, and `VTS`, then registers some domains early with `CLK_OF_DECLARE` and the rest through a `platform_driver`.

Important symbols/configuration:
- `CLKS_NR_*` define per-domain clock-ID table sizes from the dt-binding enum tail; correctness depends on matching `samsung,exynos2200-cmu.h`.
- Large `#define` register-offset sets plus `*_clk_regs[]` whitelist arrays describe the register map each domain exposes to the Samsung clock core.
- Clock topology is almost entirely declarative: `PNAME(...)` parent lists, `samsung_pll_clock`, `samsung_mux_clock`, `samsung_div_clock`, `samsung_fixed_factor_clock`, and `samsung_fixed_rate_clock`.
- `top_cmu_info`, `alive_cmu_info`, etc. are the integration objects consumed by `exynos_arm64_register_cmu()`.

Dependencies and integration role:
- Depends on Samsung clock helper layers in `clk.h` and `clk-exynos-arm64.h`, Linux OF/platform infrastructure, and Exynos2200 clock IDs from dt-bindings.
- `CMU_TOP`, `CMU_ALIVE`, and `CMU_PERIS` are registered early because later domains reference their outputs.
- The later domains are matched by `exynos2200_cmu_of_match[]` and all share `exynos2200_cmu_probe()`.

Visible risks:
- `top_fixed_factor_clks[]` assigns `CLK_DOUT_SHARED_MIF_DIV4` to `dout_mmc_div1`, `dout_mmc_div2`, and `dout_mmc_div4`; that looks like a copy/paste or ID-collision risk because three distinct names reuse one ID already used by `dout_shared_mif_div4`.
- Several mux parent tables intentionally pad with repeated `"oscclk"` entries to satisfy selector width; this mirrors hardware encoding but makes invalid/placeholder selections hard to distinguish.
- `MUX(CLK_MOUT_PERIS_GIC, ..., 0, 0)` uses a zero-width selector, which is unusual and worth checking against macro semantics and hardware docs.
- `exynos2200_cmu_probe()` ignores registration failure paths and always returns `0`, so probe-time issues may be silent.

Study notes:
- `CMU_TOP` is the root clock fabric: PLLs, shared fixed-factor outputs, then a very large fan-out of mux/div clocks feeding other domains.
- Later domains mostly expose user-facing muxes that select between `oscclk` and upstream `dout_cmu_*` clocks exported by `TOP`/`ALIVE`.
- `clk_name = "noc"` or `"dmic"` in some `samsung_cmu_info` blocks indicates the local clock used as the provider’s base output/context clock.
- This file is mostly table maintenance work: review should focus on ID uniqueness, parent-name consistency, register offsets, and whether early-vs-platform registration matches inter-domain dependencies.
