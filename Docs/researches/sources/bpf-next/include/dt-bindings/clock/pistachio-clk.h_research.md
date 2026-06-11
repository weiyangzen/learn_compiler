# Research: sources/bpf-next/include/dt-bindings/clock/pistachio-clk.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/pistachio-clk.h`
Purpose: flat DT binding namespace for the Pistachio SoC clock tree, covering PLLs, fixed-factor clocks, gates, dividers, muxes, and separate peripheral/system/external gate domains. Important symbols include category-separated numeric ranges, `CLK_NR_CLKS`, `PERIPH_CLK_NR_CLKS`, `SYS_CLK_NR_CLKS`, and `EXT_CLK_NR_CLKS`, which likely size provider arrays. Integration: consumers refer to these IDs while the clock driver maps them onto multiple logical controller tables. Risk/study note: one header serves several subdomains, so the grouping comments are part of the ABI documentation and should be preserved exactly.
