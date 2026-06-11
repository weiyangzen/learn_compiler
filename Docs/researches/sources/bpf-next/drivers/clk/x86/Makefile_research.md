# Research: sources/bpf-next/drivers/clk/x86/Makefile

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/Makefile`
Build rules for x86 clock drivers. It conditionally builds AMD FCH, Intel LPSS/PMC Atom, and Lightning Mountain CGU components. Study note: this directory mixes board-controller style platform clocks and a full SoC clock-tree driver.
