# Research: sources/bpf-next/drivers/clk/xilinx/clk-xlnx-clock-wizard.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/xilinx/clk-xlnx-clock-wizard.c`
Large driver for Xilinx Clocking Wizard and Versal Clock Wizard variants. `struct clk_wzrd` owns MMIO base, input/AXI clocks, internal helper clocks, suspend state, and output onecell data; `struct clk_wzrd_divider` tracks output/internal divider parameters. The file contains two main paths: classic wizard dynamic reconfiguration via fractional multiplier/divider registers and Versal-specific register formats/reconfiguration rules. `clk_wzrd_register_output_clocks()` builds either a direct single-output divider or an internal multiplier + divider tree plus one divider per output. Risks/study notes: the math/reconfiguration logic is dense and hardware-version sensitive, several paths directly poll lock bits before and after writes, and error tolerance is tight (`WZRD_MIN_ERR`, VCO limits, speed-grade notifier enforcing max input/AXI rates).
