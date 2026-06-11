# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra20.c

Source group: `group-001192-b3b382e4df10`
Grouped report: `Docs/researches/groups/group-001192-b3b382e4df10_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra20.c`
- Purpose: Tegra20 CAR clock driver. It builds the early clock tree from MMIO CAR/PMC registers, registers PLLs/super/peripheral/audio clocks, exposes them to DT/clkdev consumers, and installs CPU clock/reset callbacks.
- Important symbols/config:
  - Large register map for `OSC_CTRL`, PLL bases/misc regs, burst-policy regs, peripheral source regs, and CPU reset/clock regs.
  - PLL frequency tables and `tegra_clk_pll_params` for `pll_c/m/p/a/d/u/x/e`; `pll_x_params` wires `pre_rate_change` / `post_rate_change` hooks for CPU clock transitions.
  - `devclks[]`, `tegra20_clks[]`, `init_table[]`, and `tegra_clk_duplicates[]` define DT IDs, clkdev aliases, boot-time rates, and duplicate lookup names.
  - `tegra20_car_initialized` gates most clock consumers until phase-2 probe finishes.
- Dependencies:
  - Linux common clock framework plus Tegra helpers from local `clk.h` / `clk-id.h`.
  - DT bindings `tegra20-car.h`.
  - PMC mapping via `pmc_match`; EMC relies on helper APIs like `tegra20_clk_register_emc()` and `tegra20_clk_emc_driver_available()`.
- Integration role:
  - `tegra20_clock_init()` is `CLK_OF_DECLARE_DRIVER` early init: map CAR/PMC, create base clocks (`clk_m`, `pll_ref`), fixed clocks, PLLs, super clocks, periphs, audio clocks, DT provider, CPU CAR ops.
  - `tegra20_car_probe()` is late phase: registers `sclk`, clkdev lookups, applies `init_table`, then flips `tegra20_car_initialized=true`.
  - `tegra20_clk_src_onecell_get()` deliberately defers most users until late init; special-cases `CDEV1/CDEV2/CSUS` parent availability and EMC driver readiness.
- Risks:
  - Heavy use of `BUG()` / `BUG_ON()` for unexpected oscillator encoding and PLL ref divider values means malformed boot state is fatal.
  - Many rate defaults assume boot firmware/programmed oscillator wiring is sane; parent lists and mux bitfields are hand-coded.
  - Two-phase registration means consumers that bypass normal probe ordering can hit `-EPROBE_DEFER`.
  - CPU suspend/resume logic restores PLLX and burst policy directly; subtle if another agent mutates CAR state.
- Study notes:
  - `tegra20_clk_measure_input_freq()` does not measure dynamically; it decodes boot-programmed `OSC_CTRL`.
  - `tegra20_periph_clk_init()` mixes custom one-off clocks (`ac97`, `emc`, `pex`, `cdev*`, `csus`) with table-driven registration.
  - `audio` path is `audio_mux -> gate -> fixed-factor doubler -> periph gate`.
  - Good reference for older Tegra split-init model and deferred EMC exposure.
