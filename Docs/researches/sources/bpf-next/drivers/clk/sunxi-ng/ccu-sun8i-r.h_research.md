# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r.h`
- Purpose: local ID header for R-domain CCU exports.
- Important symbols/configuration: `CLK_AHB0` and `CLK_APB0` are marked as not exported by bindings but still assigned local indices; `CLK_NUMBER` ends at `CLK_IR + 1`.
- Dependencies: `sun8i-r-ccu` clock/reset DT bindings.
- Integration role: aligns the onecell clock arrays in `ccu-sun8i-r.c`.
- Risks: small numbering space means any off-by-one directly breaks consumers.
- Study notes: the comments matter because some clocks exist only as provider internals while others are binding-visible.
