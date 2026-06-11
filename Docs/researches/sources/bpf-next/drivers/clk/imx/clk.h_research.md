# Research: sources/bpf-next/drivers/clk/imx/clk.h

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/imx/clk.h`
- Central i.MX clock API header; exposes helper prototypes, PLL type enums, rate-table structs, composite flags, and many wrapper macros such as `imx_clk_pllv3`, `imx_clk_mux`, `imx_clk_gate2`, and `to_clk()` that convert `clk_hw` constructors into `struct clk *`.
- Integration role is architectural: SoC files stay declarative and use a uniform constructor layer backed by `imx_ccm_lock`; study carefully which macros implicitly add flags like `CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`, or `CLK_OPS_PARENT_ENABLE`, because those defaults materially change propagation and parent handling.
