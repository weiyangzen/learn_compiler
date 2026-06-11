# Research: sources/bpf-next/drivers/clk/socfpga/Kconfig

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/Kconfig`
Defines Intel SoCFPGA clock support and splits it into 32-bit and 64-bit families. The important configuration detail is that `CLK_INTEL_SOCFPGA32` and `CLK_INTEL_SOCFPGA64` default based on ARM vs ARM64 SoCFPGA architectures while still allowing `COMPILE_TEST`. Integration role is build selection only.
