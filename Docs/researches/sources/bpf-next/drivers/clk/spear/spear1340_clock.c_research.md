# Research: sources/bpf-next/drivers/clk/spear/spear1340_clock.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spear/spear1340_clock.c`
Purpose: SPEAr1340 clock-tree construction, similar in style to SPEAr1310 but with a different system-clock architecture and a broader peripheral set.

Important symbols/configuration: adds `SYS_CLK_CTRL` and system/AMBA synth tables (`sys_synth_rtbl`, `amba_synth_rtbl`) to drive CPU/AHB selection; maintains extensive PLL, aux, frac, CLCD, I2S, ADC, and generic synth tables; `spear1340_clk_init()` registers clocks for UART0/1, GMAC, CLCD, I2S, SPDIF, Mali, video blocks, cameras, PWM, and more.

Dependencies: same CCF/clkdev/custom SPEAr helper stack as `spear1310_clock.c`.

Integration role: SoC-specific registration layer for SPEAr1340, wiring fixed names and register encodings to generic helper implementations.

Risks/study notes: system-clock selection is more complex than 1310 because `sys_mclk`, `cpu_clk`, `cpu_div3_clk`, `ahb_clk`, and `apb_clk` chain through multiple programmable synths and muxes; as with 1310, correctness depends on ordered rate tables and exact consumer-name strings passed to `clk_register_clkdev()`.
