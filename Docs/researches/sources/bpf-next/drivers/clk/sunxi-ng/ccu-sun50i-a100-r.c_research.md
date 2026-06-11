# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.c

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.c`
PRCM/R-domain CCU driver for Allwinner A100. It builds a small always-on tree around `r_cpus`, `r_ahb`, `r_apb1`, and `r_apb2`, then exposes gates/muxes for timer, TWD, PWM, PPU, UART, I2C, IR RX, and RTC plus the matching reset lines.

Important implementation details are the variable predivider handling on `r_cpus_clk`/`r_apb2_clk`, the fixed-factor `r_ahb`, and the split between parent-data-based gates and plain string-parent gates. Dependencies are the sunxi CCU divider/gate/mp/nm helpers and dt-binding indices from the companion header. Risk is moderate: the commented omission of exported `APB1` “for R_PIO” shows that the visible tree is intentionally incomplete from a hardware perspective. Study note: compare this file with `ccu-sun20i-d1-r.c`; both follow the same PRCM-driver pattern, but A100 adds more parent-routing logic.
