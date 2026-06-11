# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra114.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra114.c`
- Purpose: full Tegra114 CAR clock driver: oscillator setup, PLL definitions, peripheral/audio/super-clock registration, reset hooks, CPU clock save/restore, and exported CPU trim helpers.
- Important symbols/configuration: large sets of CAR/PMC register offsets, PLL parameter tables (`pll_*_params`, frequency tables, divider maps), `tegra114_clks[]` presence/DT-ID map, `devclks[]`, audio PLL list `tegra114_audio_plls`, and `init_table[]`.
- Integration flow: `tegra114_clock_init()` maps CAR/PMC, allocates the clock table via `tegra_clk_init()`, initializes oscillator/fixed/PLL/peripheral/audio/super clocks, installs special reset callbacks, registers OF/devclk providers, and exposes `tegra114_clock_apply_init_table()` through `tegra_clk_apply_init_table`.
- CPU/PMC extras: provides CPU reset wait hooks, suspend/resume save of `CSITE` and `CCLKG` state, and trim-control exports (`tegra114_clock_tune_cpu_trimmers_*`) plus DFLL DVCO reset handling.
- Dependencies: heavily depends on helpers from `clk.h`, DT binding enums from `tegra114-car.h`, and generic init code from other files in this subset (`tegra_osc_clk_init`, `tegra_audio_clk_init`, `tegra_super_clk_gen4_init`, `tegra_periph_clk_init`).
- Risks: registration order is strict because later clocks depend on earlier names; many clocks are selected by `present` flags in `tegra114_clks[]`; several helper functions directly poke hardware and assume `clk_base` is globally initialized.
- Study notes: this is the SoC composition file. The reusable logic lives elsewhere; this file binds it to Tegra114 register layout, DT IDs, and boot-time defaults.
