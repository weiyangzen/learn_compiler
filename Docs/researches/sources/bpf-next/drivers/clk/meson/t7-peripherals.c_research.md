# Research: sources/bpf-next/drivers/clk/meson/t7-peripherals.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/meson/t7-peripherals.c`
- Purpose/integration: Peripheral clock controller for Amlogic T7, bound as `amlogic,t7-peripherals-clkc`, with exported IDs in `t7_peripherals_hw_clks[]`. Compared with S4 it covers T7-specific domains such as DSPA/DSPB, Anakin, MIPI CSI PHY/ISP, more SPICC instances, AO PWM banks, and updated system gate inventory.
- Important details/risks: Reuses Meson composite clock macros and dual-divider RTC/CEC patterns, but parent naming and topology differ (`gp1`, `vid_pll0`, `sys`, `fix`, external RMII pad). Study the clock-ID mapping array carefully: it is the externally consumed ABI; risks include sparse/nonlinear parent tables (`t7_eth_rmii_parents_val_table`), muxes marked `CLK_SET_RATE_NO_REPARENT`, and critical system gates like `sys_gic` that must never be disabled.
