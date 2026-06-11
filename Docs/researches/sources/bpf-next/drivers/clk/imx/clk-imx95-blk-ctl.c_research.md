# Research: sources/bpf-next/drivers/clk/imx/clk-imx95-blk-ctl.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx95-blk-ctl.c`
- Purpose: generic block-control clock driver for multiple i.MX94/i.MX95 CSR-style blocks, supporting gate/divider/mux registration from per-block data tables.
- Important symbols: `imx95_blk_ctl`, `imx95_blk_ctl_clk_dev_data`, `imx95_blk_ctl_dev_data`, data tables for VPU/CAM/LVDS/DISPMIX/NETCMIX/HSIO, and `imx95_bc_probe()`.
- Dependencies: dt-bindings for i.MX94/95 clock IDs, runtime PM, plain CCF `clk_hw_register_{gate,divider,mux}`, APB parent clock from `devm_clk_get(dev, NULL)`.
- Integration role: common probe reads block-specific match data, enables APB access clock, optionally enables runtime PM, registers child clocks, publishes them, then populates OF children.
- Risks/study notes: suspend/resume only saves/restores one register at `clk_reg_offset`, so the implementation assumes all relevant state is in that register; cleanup unregisters clocks but does not explicitly unwind already-enabled APB/runtime PM paths on every early-return path.
