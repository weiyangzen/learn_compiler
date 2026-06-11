# Research: sources/bpf-next/drivers/clk/x86/Kconfig

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/Kconfig`
Kconfig entry for the MaxLinear/Intel Lightning Mountain CGU driver. `CLK_LGM_CGU` requires OF and MMIO, selects `MFD_SYSCON` and `OF_EARLY_FLATTREE`, and is limited to x86 or compile-test. Integration note: it covers the three-source build set in the x86 Makefile (`clk-cgu.o`, `clk-cgu-pll.o`, `clk-lgm.o`).
