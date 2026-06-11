# Research: sources/bpf-next/drivers/clk/clk-clps711x.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-clps711x.c`
- Purpose: early DT clock init for Cirrus CLPS711X/EP7209 platforms, deriving a fixed set of SoC clocks directly from syscon registers and publishing them as onecell clocks.
- Important symbols/config: `clps711x_clk_init_dt()` computes `f_pll`, `f_cpu`, `f_bus`, `f_tim`, `f_pwm`, `f_spi` from startup properties and hardware flags, configures timer mode bits in `SYSCON1`, then registers a mix of fixed-rate, divider-table, and fixed-factor clocks.
- Dependencies/integration/risk/study notes: uses `CLK_OF_DECLARE`, `of_iomap()`, raw MMIO, and `dt-bindings/clock/clps711x-clock.h`. Risks are heavy early-boot assumptions (`BUG_ON`, `WARN_ON`, no unwind on registration failures), direct timer reprogramming inside clock init, and dependence on a `startup-frequency` DT property when PLL multiplier sanity check fails.
