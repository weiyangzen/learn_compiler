# Research: sources/bpf-next/drivers/clk/mvebu/Makefile

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/Makefile`
- Purpose: object list for MVEBU clock support.
- Important symbols/configuration: common helpers (`common.o`, `clk-cpu.o`, `clk-corediv.o`, `armada_ap_cp_helper.o`) and SoC-specific files are conditionally built from Kconfig symbols.
- Dependencies/integration: reflects the split between shared infrastructure and per-SoC implementations.
- Risks/study notes: `ARMADA_37XX_CLK` builds three separate sources, and `ARMADA_XP_CLK` also includes `mv98dx3236.o` from outside this prompt subset.
