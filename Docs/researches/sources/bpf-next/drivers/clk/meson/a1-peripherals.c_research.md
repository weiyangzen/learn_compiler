# Research: sources/bpf-next/drivers/clk/meson/a1-peripherals.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/meson/a1-peripherals.c`
- Purpose: Amlogic A1 peripherals clock-controller definition as a large static graph of `clk_regmap`, fixed-factor, mux, divider, gate, and dual-divider clocks.
- Important symbols: register offsets for A1 peripheral clock block; reusable parent tables such as `a1_sys_parents`, `a1_dsp_parents`, `a1_pwm_*_parents`; major clock chains for `sys`, DSPA/DSPB, RTC/32k, PWM A-F, SPI/SPIFC, USB bus, SD/eMMC, PSRAM, DMC, CECA/B 32k; provider table `a1_peripherals_hw_clks`.
- Dependencies: Meson helpers `clk-regmap`, `clk-dualdiv`, `meson-clkc-utils`, and DT clock IDs from `amlogic,a1-peripherals-clkc.h`.
- Integration role: pure data-driven provider consumed by generic `meson_clkc_mmio_probe`; exports a dense clock-ID-to-`clk_hw` array for DT clients.
- Risks: heavy use of `CLK_IGNORE_UNUSED` on peripheral gates preserves legacy behavior but can mask unused-clock cleanup issues. Many clocks use `*_ro_ops`, so runtime rate/parent changes are intentionally blocked even though topology is exposed. The graph is large and hand-authored, so parent-ID/table mismatches are an obvious maintenance hazard.
- Study notes: the file follows repeatable patterns: mux -> divider -> gate chains, plus bulk pclk gates via `MESON_PCLK`. The final `a1_peripherals_hw_clks[]` array is the best summary of externally visible clock IDs.
