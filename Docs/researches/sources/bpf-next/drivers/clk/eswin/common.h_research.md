# Research: sources/bpf-next/drivers/clk/eswin/common.h

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/eswin/common.h`
Purpose: shared data structures, enums, flags, and initializer macros for ESWIN clock descriptors.

Important symbols/configuration: rate bounds (`APLL_HIGH_FREQ`, `PLL_HIGH_FREQ`, etc.), private divider flag `ESWIN_PRIV_DIV_MIN_2`, clock type enum, `eswin_clock_data`, descriptor structs for divider/fixed-rate/fixed-factor/gate/mux/pll, typed union `eswin_clk_info`, and macro initializers `ESWIN_DIV`, `ESWIN_GATE_TYPE`, `ESWIN_MUX_TYPE`, `ESWIN_PLL`, etc.

Dependencies: common clock framework parent-data model, kernel bit macros, platform-device types.

Integration role: common schema shared between `clk.c` and SoC files such as `clk-eic7700.c`.

Risks: macros generate dense table initializers with little compile-time semantic checking; some fields are overloaded (`pid` means parent clock ID only for `eswin_clk_info` typed descriptors, while raw descriptors use `parent_data` directly).

Study notes: this header explains why `clk-eic7700.c` can describe a large tree compactly. The `eswin_clk_info` union is the second-stage dependency format.
