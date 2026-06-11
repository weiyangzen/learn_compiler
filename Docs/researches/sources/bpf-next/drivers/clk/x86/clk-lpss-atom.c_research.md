# Research: sources/bpf-next/drivers/clk/x86/clk-lpss-atom.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/clk-lpss-atom.c`
Very small Intel LPSS Atom clock provider. The probe allocates `lpss_clk_data`, registers a single 100 MHz fixed-rate `"lpss_clk"`, stores it as driver data, and returns. Integration role: this is a platform clock source for LPSS consumers rather than a full clock tree.
