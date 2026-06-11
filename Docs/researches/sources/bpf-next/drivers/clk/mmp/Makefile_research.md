# Research: sources/bpf-next/drivers/clk/mmp/Makefile

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/mmp/Makefile`
- Purpose/integration: Build map for the MMP clock subsystem: common helper objects are always built in this directory, while SoC-specific clock providers are conditioned on config symbols like `COMMON_CLK_PXA1908`, `COMMON_CLK_MMP2`, and `MACH_MMP_DT`.
- Important details/risks: `obj-y` means core helpers such as `clk-apbc.o`, `clk-apmu.o`, and `clk.o` are unconditional once the directory is entered. Any reorganization must preserve these always-built dependencies or SoC-specific files will fail to link.
