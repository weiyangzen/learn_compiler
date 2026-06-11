# Research: sources/bpf-next/arch/arm/mach-omap1/clock_data.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/clock_data.c`
Purpose: static OMAP1 clock-tree description plus arch-time clock registration and late DPLL fixup. Important symbols: many `struct omap1_clk` instances (`ck_ref`, `ck_dpll1`, `arm_ck`, `dsp_ck`, UART/MMC/USB clocks, `virtual_ck_mpu`, etc.), `omap_clks[]` clkdev map, `omap1_clk_init()`, `omap1_clk_late_init()`, and `cpu_mask`. Dependencies: `clock.c` behaviors, SoC detection helpers, SRAM clock reprogramming, board special case `machine_is_ams_delta()`. Integration role: builds the actual OMAP1 clock topology and exports it to drivers through clkdev/CCF. Risks/study notes: very hardware-specific and full of implicit parent/rate relationships; init relies on bootloader-programmed PLL state and then partially normalizes it.
