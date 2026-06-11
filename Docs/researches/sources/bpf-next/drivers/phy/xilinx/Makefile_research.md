# Research: sources/bpf-next/drivers/phy/xilinx/Makefile

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/xilinx/Makefile`
- Purpose: wires the Xilinx PHY object into the kernel build.
- Key configuration: `obj-$(CONFIG_PHY_XILINX_ZYNQMP) += phy-zynqmp.o`.
- Integration/risk/study notes: trivial but important linkage point; module/object presence is wholly controlled by the single Kconfig symbol, so missing driver build usually traces back to `CONFIG_PHY_XILINX_ZYNQMP`.
