# Research: sources/bpf-next/drivers/clk/zynq/clkc.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/zynq/clkc.c`
Monolithic early-init clock-tree builder for Zynq PS7. It resolves the SLCR base from DT, defines many register aliases, then `zynq_clk_setup()` creates fixed `ps_clk`, three PLL muxes, CPU clocks, watchdog/DDR/DCI/peripheral clocks, FCLKs, GEM/CAN/DBG/APER clocks, and finally publishes a onecell provider. Much of the topology is hand-built with `clk_register_mux()`, `clk_register_divider()`, `clk_register_gate()`, and `clk_register_fixed_factor()`, with helper functions for FCLK and peripheral-clock registration. Risks/study notes: this code is highly imperative and DT-name dependent, uses `BUG()` on several failures, leaks many allocated strings/locks by design for boot lifetime, and assumes bootloader-configured debug clocks may need to remain enabled.
