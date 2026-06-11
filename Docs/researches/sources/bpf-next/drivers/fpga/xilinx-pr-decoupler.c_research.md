# Research: sources/bpf-next/drivers/fpga/xilinx-pr-decoupler.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/xilinx-pr-decoupler.c`
- Purpose: FPGA bridge driver for Xilinx PR Decoupler / DFX AXI Shutdown Manager IP, exposing decouple/couple control as bridge enable state.
- Important symbols: MMIO control register at `CTRL_OFFSET`; `CTRL_CMD_DECOUPLE` vs `CTRL_CMD_COUPLE`; `xlnx_pr_decoupler_enable_set()` and `enable_show()` wrap MMIO with clock enable/disable; `xlnx_config_data` selects human-readable bridge name from DT match data.
- Dependencies/integration: platform driver with OF match table, `devm_clk_get("aclk")`, `devm_platform_ioremap_resource()`, and `fpga_bridge_register()/unregister()`.
- Risks: per-call `clk_enable()/clk_disable()` assumes clock can be toggled cheaply and safely around single register accesses. Probe prepares the clock once and only unprepares it on remove or registration failure.
- Study notes: bridge “enable” means fabric coupled, not disabled; `enable_show()` returns `!status`, so register `0` maps to enabled.
