# Research: sources/bpf-next/include/dt-bindings/clock/mt8167-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8167-clk.h`
Purpose: MT8167 extension header built on top of MT8516 by direct inclusion and additive IDs. Important symbols are computed offsets like `CLK_APMIXED_TVDPLL (CLK_APMIXED_NR_CLK + 0)` and similar `CLK_TOP_*` additions, plus native `MFGCFG`, `MMSYS`, `IMGSYS`, and `VDECSYS` groups.
Dependencies/integration: explicitly depends on [`mt8516-clk.h`](sources/bpf-next/include/dt-bindings/clock/mt8516-clk.h), reusing its ABI and appending MT8167-only clocks. Risks/study notes: this inheritance model means `CLK_*_NR_CLK` in the base header are part of the offset contract; changing the base would cascade into this file.
