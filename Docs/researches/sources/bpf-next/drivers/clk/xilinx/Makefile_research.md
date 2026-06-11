# Research: sources/bpf-next/drivers/clk/xilinx/Makefile

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/xilinx/Makefile`
Build manifest for Xilinx clock IP blocks. It ties `CONFIG_XILINX_VCU` to `xlnx_vcu.o` and `CONFIG_COMMON_CLK_XLNX_CLKWZRD` to `clk-xlnx-clock-wizard.o`. Study note: the directory is IP-core oriented, not SoC-topology oriented.
