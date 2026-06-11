# Research: sources/bpf-next/include/dt-bindings/clock/eswin,eic7700-clock.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/eswin,eic7700-clock.h`
Purpose: massive EIC7700 clock-controller ABI spanning PLLs, muxes, dividers, gates, and fixed-factor clocks. Important symbols: root PLL outputs, many `MUX_*`, `DIV_*`, `GATE_*`, fixed factors, and late additions like `CLK_GATE_NOC_WDREF`. Dependencies/integration: flat global namespace for the EIC7700 clock provider; DTS can reference both consumer clocks and internal topology nodes. Risks/study notes: very high surface area, mixed semantic types in one ID space, and no terminal count; review must track whether a given ID is a parent candidate, a programmable divider, or a gate leaf.
