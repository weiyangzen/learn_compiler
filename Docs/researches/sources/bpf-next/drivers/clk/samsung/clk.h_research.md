# Research: sources/bpf-next/drivers/clk/samsung/clk.h

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk.h`
Declares the Samsung clock-provider data model and the macros used to build static clock description tables. Important content includes `struct samsung_clk_provider`, descriptor structs for aliases/fixed/fixed-factor/mux/div/gate/PLL/CPU clocks, `struct samsung_cmu_info`, and macros like `FRATE`, `MUX`, `DIV`, `GATE`, `PLL`, `CPU_CLK`. It is the schema tying SoC-specific data files to `clk.c`/`clk-pll.c`; study focus should be on which descriptor fields are interpreted by which helper and on the variable-length `clk_data.hws` tail placement requirement.
