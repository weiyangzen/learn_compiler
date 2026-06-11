# Research: sources/bpf-next/include/dt-bindings/clock/axg-clkc.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/axg-clkc.h`
Purpose: main Meson AXG clock tree ID catalog. Important symbols: PLL roots, `FCLK_DIV*`, peripheral gates, SD/eMMC composites, PCIe clocks, video/vpu/vapb chains, and measurement clocks. Dependencies/integration: used by the AXG top-level clock provider and DTS `clocks = <&clkc ID>` consumers. Risks/study notes: large mixed namespace of roots, gates, muxes, dividers, and video subclocks with no count macro; video clock paths are especially hierarchical and easy to misuse.
