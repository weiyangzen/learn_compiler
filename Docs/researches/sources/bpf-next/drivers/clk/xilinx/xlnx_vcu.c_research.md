# Research: sources/bpf-next/drivers/clk/xilinx/xlnx_vcu.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/xilinx/xlnx_vcu.c`
VCU initialization and clock-provider driver. It handles reset/isolation through GPIO and a logicore/syscon regmap, registers a VCU PLL clock plus a required fixed `/2` post-divider, and exposes four leaf clocks (`ENC/DEC core/MCU`) each as mux+divider+gate chains between `pll_ref` and `vcu_pll_post`. `struct vcu_pll` implements PLL rate selection by choosing a feedback divider with configuration lookup in `xvcu_pll_cfg[]`; enable waits for lock and then clears bypass. Risks/study notes: `xvcu_register_pll_post()` enforces `CLKOUTDIV == 1` and fails otherwise, unregister order in `xvcu_clk_hw_unregister_leaf()` checks `divider` twice and may skip divider cleanup logic awkwardly, and clock provider setup is intertwined with hardware reset sequencing.
