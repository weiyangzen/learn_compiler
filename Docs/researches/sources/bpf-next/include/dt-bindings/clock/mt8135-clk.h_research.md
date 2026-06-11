# Research: sources/bpf-next/include/dt-bindings/clock/mt8135-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8135-clk.h`
Purpose: older MT8135 binding header with top, apmixed, infra, and peri clock IDs. Important symbols mix fixed PLL-derived rates (`MAINPLL_*`, `UNIVPLL_*`) with mux selectors (`CLK_TOP_*_SEL`) and classic peripheral gates.
Dependencies/integration: serves as a stable DT ABI for an early MediaTek common clock driver generation. Risks/study notes: numbering begins at `1` in all major groups; this older style often encodes only public/exported clocks, not every internal node.
