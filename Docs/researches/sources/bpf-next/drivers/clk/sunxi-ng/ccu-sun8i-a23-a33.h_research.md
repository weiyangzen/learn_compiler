# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a23-a33.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a23-a33.h`
- Purpose: shared clock ID header for both A23 and A33 CCU drivers.
- Important symbols/configuration: defines common `CLK_*` indices plus comments documenting exported clocks and internal gaps; `CLK_NUMBER` is `CLK_ATS + 1`.
- Dependencies: A23/A33 DT clock/reset binding headers.
- Integration role: both `ccu-sun8i-a23.c` and `ccu-sun8i-a33.c` build their onecell clock tables against this numbering.
- Risks: sharing one numbering scheme across two related but non-identical drivers requires careful slot compatibility.
- Study notes: comments highlight where a clock exists conceptually but is exported via binding-generated numbering rather than a local define.
