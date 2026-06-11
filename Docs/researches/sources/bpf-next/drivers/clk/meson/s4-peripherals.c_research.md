# Research: sources/bpf-next/drivers/clk/meson/s4-peripherals.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/meson/s4-peripherals.c`
- Purpose/integration: MMIO-backed common clock controller driver for Amlogic S4 peripheral clocks, registered through `meson_clkc_mmio_probe` with DT compatible `amlogic,s4-peripherals-clkc`. It defines the whole exported clock tree in `s4_peripherals_hw_clks[]`, wiring RTC/CEC low-rate clocks, SYS clocks, video/vpu/mali/media clocks, storage, SPI, PWM, SARADC, debug/gen, and many peripheral gate clocks indexed by `dt-bindings/clock/amlogic,s4-peripherals-clkc.h`.
- Important details/risks: Heavy use of `clk_regmap`, `meson_clk_dualdiv_ops`, `meson_vid_pll_div_ro_ops`, fixed-factor clocks, and `MESON_PCLK`/`MESON_COMP_*` macros; several clocks are explicitly read-only because ROM/security makes writes crash the system (`sys_clk`, `fixed`-style sources). Study parent tables with skipped indices (`s4_sysclk_parents_val_table`, CTS/HDMI tables) and the many `CLK_IGNORE_UNUSED` gates, since mismatched DT IDs, parent index assumptions, or clearing “historical” ignore flags can break boot-critical hardware.
