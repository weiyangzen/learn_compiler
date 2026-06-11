# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun6i-ar100.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun6i-ar100.c`
Implements the AR100 clock as a factor clock backed by the shared `clk-factors.h` helpers. `sun6i_get_ar100_factors()` computes shift `p` and divider `m` for the formula `rate = (parent_rate >> p) / (m + 1)`, `sun6i_ar100_config` describes the bitfield layout, and `sunxi_factors_register()` does the actual CCF registration. Integration role is a thin SoC-specific wrapper around the generic factors framework; study focus is the divider-selection heuristic and the use of a single global spinlock for the register block.
