# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra30.c

Source group: `group-001192-b3b382e4df10`
Grouped report: `Docs/researches/groups/group-001192-b3b382e4df10_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra30.c`
- Purpose: Tegra30 CAR clock driver, structurally similar to Tegra20 but with expanded oscillator support, extra PLLs/peripherals, split early/late init, and PMC-backed CPU power checks.
- Important symbols/config:
  - Register definitions for oscillator decoding, PLLs, audio sync blocks, super-clock policy registers, EMC, and CPU reset/clock control.
  - PLL tables/params for `pll_c/m/p/a/d/d2/u/x/e`; `pll_m_params` uses PMC override regs and is marked fixed.
  - `devclks[]`, `tegra30_clks[]`, `init_table[]`, `tegra_clk_duplicates[]`, `tegra30_audio_plls[]` encode published clocks, aliases, and initial boot policy.
  - `tegra30_car_initialized` gates DT clock access until phase-2 probe finishes.
- Dependencies:
  - CCF/Tegra helper layer, PMC API (`tegra_pmc_cpu_is_powered()`), DT bindings `tegra30-car.h`, and shared EMC registration helper `tegra20_clk_register_emc()`.
- Integration role:
  - `tegra30_clock_init()` early-maps CAR/PMC, initializes oscillator/fixed clocks, partial PLLs, super clocks, peripheral clocks, audio clocks, duplicate clkdevs, DT provider, and CPU CAR ops.
  - `tegra30_car_probe()` late-registers remaining runtime-PM-sensitive clocks (`pll_c`, `pll_e`, `pll_m`, `sclk`), publishes clkdev aliases, applies `init_table`, and marks CAR initialized.
  - `tegra30_clk_src_onecell_get()` defers most consumers until late init and additionally defers EMC until its driver is available.
- Risks:
  - Same two-phase exposure hazards as Tegra20; premature consumers get `-EPROBE_DEFER`.
  - Boot-state validation is lighter than Tegra210; misprogrammed oscillator or PLL settings mostly surface later as bad rates.
  - Some mappings/aliases appear typo-prone or legacy-shaped, e.g. `"tengra_camera"` in one `devclks` entry.
  - CPU suspend/resume directly restores PLLX/burst context and assumes policy encoding only uses idle/run cases; other policy states hit `BUG()`.
- Study notes:
  - `tegra30_pll_init()` intentionally leaves some critical PLL registration for late probe, unlike Tegra210’s mostly single-pass init.
  - Audio sync clocks are delegated to common `tegra_audio_clk_init()`, while periph tables handle only a small Tegra30-specific subset.
  - `tegra30_cpu_rail_off_ready()` combines CAR reset state and PMC power state checks, unlike Tegra20’s simpler reset-bit test.
