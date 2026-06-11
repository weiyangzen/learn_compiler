# Research: sources/bpf-next/include/dt-bindings/clock/bm1880-clock.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bm1880-clock.h`
Purpose: Bitmain BM1880 clock-controller ABI. Important symbols: PLL roots, bus clocks, peripheral clocks, multiple divider/mux nodes, and `BM1880_NR_CLKS`. Dependencies/integration: this header exposes both top-level functional clocks and internal intermediate clocks to the BM1880 clock driver and DTS. Risks/study notes: large flat namespace with many internal dividers/muxes; `NR_CLKS` is the only explicit size marker.
