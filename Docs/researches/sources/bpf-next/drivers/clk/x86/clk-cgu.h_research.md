# Research: sources/bpf-next/drivers/clk/x86/clk-cgu.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/clk-cgu.h`
Shared descriptor/runtime header for Lightning Mountain clocks. It defines runtime structs for mux/divider/ddiv/gate/pll clocks, provider state, branch/PLL/DDIV descriptor structures, registration macros (`LGM_PLL`, `LGM_DDIV`, `LGM_MUX`, `LGM_DIV`, `LGM_GATE`, `LGM_FIXED`, `LGM_FIXED_FACTOR`), flag bits, and inline regmap helpers. Study note: this header encodes the data-driven style of the LGM clock driver; SoC files mostly instantiate large static arrays with these macros.
