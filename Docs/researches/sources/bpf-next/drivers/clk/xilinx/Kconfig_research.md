# Research: sources/bpf-next/drivers/clk/xilinx/Kconfig

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/xilinx/Kconfig`
Two Kconfig options for Xilinx clock-related IP: `XILINX_VCU` for VCU isolation/PLL control and `COMMON_CLK_XLNX_CLKWZRD` for the Clocking Wizard IP. Both depend on OF/HAS_IOMEM constraints relevant to MMIO-backed programmable clock blocks; `XILINX_VCU` selects `REGMAP_MMIO`.
