# Research: sources/bpf-next/arch/mips/bcm63xx/clk.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/clk.c`
Purpose: BCM63xx custom clock framework implementation and clkdev tables. Important symbols: private `struct clk`, per-block gate setters (`enetx_set`, `enetsw_set`, `spi_set`, etc.), exported `clk_enable/disable/get_rate`, SoC-specific `clk_lookup` tables, `bcm63xx_clk_init()`. Dependencies: PERF clock-control registers, reset helper, clkdev APIs, CPU ID macros. Integration: provides clocks to platform drivers by conventional clock names. Risks/study notes: reference counting is manual and only partially modeled; some clocks cascade into others or trigger resets on enable, so ordering matters beyond simple gating.
