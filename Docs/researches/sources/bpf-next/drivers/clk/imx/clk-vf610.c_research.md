# Research: sources/bpf-next/drivers/clk/imx/clk-vf610.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-vf610.c`
- VF610-specific clock tree bring-up for the i.MX common clock framework; defines CCM/ANATOP register offsets, parent selector tables, `pll4_audio_div_table`, `clk[VF610_CLK_END]`, suspend snapshots, and the `vf610_clocks_init()` OF entry point.
- Integrates DT fixed clocks, PLLv3/PFD/mux/divider/gate nodes, sets initial QSPI/SAI parents and rates, enables a small always-on set via `clks_init_on`, then registers a onecell provider with `CLK_OF_DECLARE`; main risks are hard `BUG_ON()` on missing MMIO nodes, strict dependence on `vf610-clock.h` index ordering and `VF610_CLK_END`, and suspend/resume only restoring selected CCM registers.
