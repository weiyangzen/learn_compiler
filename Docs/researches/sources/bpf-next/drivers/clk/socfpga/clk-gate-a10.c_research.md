# Research: sources/bpf-next/drivers/clk/socfpga/clk-gate-a10.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-gate-a10.c`
Implements Arria10-style gate clocks that may also include an exponential divider. Core logic is `socfpga_gate_clk_recalc_rate()`, mutable `gateclk_ops`, and `__socfpga_gate_init()` which parses DT properties like `clk-gate`, `fixed-divider`, and `div-reg`, then registers a `clk_hw` and DT provider. It depends on the global `clk_mgr_a10_base_addr` from the PLL code and on standard gate ops from CCF; integration is node-by-node DT clock instantiation. Risk: `gateclk_ops.enable/disable` are written into a shared static ops struct at init time, so the design assumes non-concurrent one-time setup.
