# Research: sources/bpf-next/drivers/clk/x86/clk-fch.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/clk-fch.c`
AMD FCH platform clock driver with two behavior modes selected by CPU PCI ID. For supported IDs (`AMD_CPU_ID_ST`), it exposes 48 MHz and 25 MHz fixed parents, a mux selecting the auxiliary output source, and a gate named `oscout1`; otherwise it only exposes a 48 MHz gated output. Dependencies are platform data (`struct fch_clk_data`), root PCI enumeration, and common clkdev registration. Risks/study notes: `fch_clk_remove()` appears to invert the count logic when deciding how many clocks to unregister, so ST vs non-ST teardown may be wrong.
